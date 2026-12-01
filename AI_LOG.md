# AI Log

> Fill this with YOUR real interactions. The brief requires 5-10 entries, including at least 2 where the AI was wrong.
> Do not copy entries you did not actually experience; you must be able to explain each one in a live demo.

## Entry template
**Tool / date:**
**Prompt (what I asked):**
**What the AI did:**
**Was it right?** yes / no
**How I noticed (if wrong):**
**How I fixed it / what I changed:**

---

## 1. Initial design prompt
_Paste the prompt you gave the AI with the assignment text, and which decisions you accepted/changed._

## 2. Returning-visitor identification
_Which options did the AI suggest (name only, email, cookie)? Why did you choose the cookie token?_

## 3. Upload validation
_What did you ask for? What did you verify yourself?_

## 4. Concurrency
_How did you decide on SQLite WAL + transactions? How did you test it (`tests/run.php`)?_

## 5. A case where the AI was WRONG (#1)
_Ideas to check on your own machine while testing, only log it if it really happened:_
- _post_max_size smaller than 5 files x 5 MB silently empties `$_POST`/`$_FILES`_
- _`php -S` ignores `.htaccess`, so confirm uploads can't run as PHP_
- _Phone photos appear sideways without EXIF orientation handling_
- _Display not advancing / replaying the same photo (queue bug)_

## 6. A case where the AI was WRONG (#2)

## 7. Consent / privacy decisions

## 8. Testing
