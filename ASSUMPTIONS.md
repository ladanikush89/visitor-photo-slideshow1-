# Assumptions

| # | Gap in the brief | Choice made | Why |
|---|------------------|-------------|-----|
| 1 | How is a returning visitor identified? | A random 256-bit token in an HttpOnly, SameSite cookie (1 year). Only its SHA-256 hash is stored. Name is **not** the identity. | Names are not unique ("Rahul") and anyone could impersonate someone by typing their name and seeing/adding to their photos. No passwords/emails keeps the kiosk flow to one screen. |
| 2 | Same person on a new phone / cleared cookies | Treated as a new visitor. | Accepted trade-off of the cookie approach. Future option: optional email or 4-digit PIN. |
| 3 | Is a name required to be real? | Any 1-50 character display name. Control characters stripped, output HTML-escaped. | It is a display label, not an account. |
| 4 | Consent | Mandatory checkbox on every upload; timestamp stored per photo (`consent_at`). Visitor can delete all their data from the page; admin can remove any photo. | Photos are shown publicly, so consent must be explicit, recorded and revocable. Uploader also confirms people in the photo agree. |
| 5 | Allowed files | JPEG, PNG, WebP, max 5 MB each, max 5 per upload, max 40 megapixels, 20 photos/visitor/hour. | Keeps phones' normal photos working while limiting abuse and memory use. |
| 6 | "Specific duration" | 8 seconds per slide, configurable via `SLIDE_SECONDS`. | Long enough to see, short enough for a queue of visitors. |
| 7 | "As soon as an upload completes" | Display polls every 2 s; a new photo **interrupts** the current slide and plays next (worst-case ~2 s delay). | Simple and works on any smart-TV browser; no websocket server needed. |
| 8 | Playing previous photos of a returning visitor | After the new photo(s), that visitor's earlier photos play once, then everything returns to normal rotation. | Matches the brief without replaying forever. |
| 9 | When nobody is uploading | Display loops through all stored photos. | Keeps the screen alive. |
| 10 | Content moderation | No automatic image moderation. Admin page lets staff remove photos. | Out of scope for the assignment; a human moderator is realistic for a small event. |
| 11 | Retention | Photos stay until deleted by the visitor or admin. | Required for "returning visitor" feature. Event organiser can wipe `storage/` and `public/uploads/`. |
| 12 | Image privacy | Every upload is decoded and re-encoded as JPEG (max 1920 px), which strips EXIF/GPS and any hidden payload. Server picks the filename. | Prevents location leaks and malicious files. |
| 13 | Database | SQLite in WAL mode. | Zero setup; handles the small concurrent write load of a venue (see ARCHITECTURE). |
| 14 | One display | A single display screen is assumed; many can be opened, each keeps its own queue. | Brief mentions one TV/computer display. |
