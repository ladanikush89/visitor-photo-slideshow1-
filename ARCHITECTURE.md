# Architecture

## Stack choice
| Choice | Reason |
|--------|--------|
| Plain PHP 8 | Assignment requirement; simple to explain line by line, no framework magic. |
| SQLite (PDO) + WAL | No server to install; WAL lets the display read while uploads write; `busy_timeout` makes simultaneous uploads queue instead of fail. Swap to MySQL by changing `db()` only. |
| GD | Ships with PHP; used to validate, rotate, resize and strip metadata. |
| Polling (2 s) instead of WebSockets | Works on any shared host and any TV browser; PHP is not good at long-lived sockets. |
| Cookie token | Identification without accounts (see ASSUMPTIONS #1). |

## Data model
```mermaid
erDiagram
    VISITORS ||--o{ PHOTOS : uploads
    VISITORS {
        int id PK
        text token_hash UK "sha256 of cookie token"
        text name
        text created_at
        text last_seen
    }
    PHOTOS {
        int id PK
        int visitor_id FK "ON DELETE CASCADE"
        text filename UK "random 32-hex .jpg"
        text consent_at
        text created_at
    }
```

## Upload flow
```mermaid
sequenceDiagram
    participant P as Phone (index.php)
    participant S as upload.php
    participant D as SQLite
    participant T as TV (display.php)
    P->>S: POST name, consent, photos[], csrf
    S->>S: CSRF, name, consent, count, rate limit
    S->>S: per file: size, finfo MIME, getimagesize, re-encode JPEG
    S->>D: BEGIN; upsert visitor; INSERT photos; COMMIT
    S-->>P: JSON {saved, rejected[]}
    loop every 2 s
        T->>D: GET api/photos.php
        D-->>T: all photos (id, visitor_id, name, url)
    end
    T->>T: new id found -> play it now, then that visitor's older photos
```

## Key decisions
- **Returning visitor:** cookie token, hash stored. See ASSUMPTIONS #1.
- **Privacy/consent:** required checkbox + stored timestamp, self-service delete (cascades and removes files), admin removal, EXIF stripped, names HTML-escaped, uploads never executable (`.htaccess` + server-generated `.jpg` names).
- **Validation:** MIME sniffed from content (not the client), real image decode, size/count/megapixel/rate limits, `post_max_size` overflow detected, CSRF token on every state-changing request.
- **Concurrency:** each request writes in its own transaction; random filenames can't collide; SQLite waits up to 5 s for the write lock; the display only reads. Tested with 5 parallel writers in `tests/run.php`.
- **Display logic:** client keeps a priority queue (new photo, then that visitor's earlier photos) in front of a round-robin of all photos; deleted photos disappear on the next poll.

## Known limitations
Cookie identity is per-browser; SQLite is single-writer (fine for hundreds of uploads per hour, not thousands per second); rate limit is per visitor cookie, not per IP; no automated nudity/abuse detection.
