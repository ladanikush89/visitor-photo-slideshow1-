# Visitor Photo Slideshow

Visitors enter their name, accept a consent notice and upload photos from their phone. Each new photo
appears on a TV/computer display within about two seconds and plays for a configurable time.
If the visitor has been here before, their earlier photos play right after the new one.

**Deployed link:** _add yours here (e.g. a free PHP host / VPS)_

## Tech stack
PHP 8.1+ (no framework) · SQLite via PDO · GD for image processing · vanilla JS · Apache or PHP built-in server.

## Pages
| URL | Purpose |
|-----|---------|
| `/index.php` | Visitor upload form (also lets a returning visitor delete their data) |
| `/display.php` | Full-screen slideshow for the TV (open in a browser, press F11) |
| `/admin.php` | Moderation: remove any photo (HTTP Basic auth, password from `.env`) |
| `/api/photos.php` | JSON feed the display polls every 2 s |

## Setup
Requirements: PHP 8.1+ with extensions `pdo_sqlite`, `gd`, `fileinfo`, `mbstring` (`exif` recommended).

```bash
cp .env.example .env          # then edit ADMIN_PASSWORD etc.
php -d upload_max_filesize=6M -d post_max_size=30M -S 0.0.0.0:8000 -t public
```
- Visitors: `http://<your-ip>:8000/index.php` (put a QR code of this on a poster)
- TV: `http://<your-ip>:8000/display.php`

On Apache/Nginx set the document root to `public/`, make `storage/` writable by PHP, and set
`upload_max_filesize >= 6M` and `post_max_size >= 30M` (5 files x 5 MB + overhead).
Use HTTPS in production (camera uploads and cookies expect it).

## Configuration (`.env`)
`ADMIN_PASSWORD`, `SLIDE_SECONDS` (default 8), `MAX_UPLOAD_MB` (5), `MAX_FILES_PER_UPLOAD` (5), `MAX_PHOTOS_PER_HOUR` (20).

## Tests
```bash
php tests/run.php        # automated: validation, image processing, 5 concurrent writers, cascade delete
```
Manual end-to-end checklist: `tests/MANUAL_TEST_PLAN.md`.

## Docs
`ASSUMPTIONS.md` · `ARCHITECTURE.md` · `AI_LOG.md`
