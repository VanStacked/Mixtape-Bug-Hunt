# Mixtape Bug Hunt — Submission

## AI Usage

I used AI assistance throughout this project primarily for navigation and debugging support, not for finding bugs blindly.

- **Codebase orientation:** Used AI to help interpret Flask/SQLAlchemy patterns I was less familiar with (e.g., how `flask shell` works, how to run Python code vs. PowerShell commands, how the association tables like `playlist_entries` connect to the models).
- **Debugging workflow:** For each bug, I read the relevant service file myself first to form a hypothesis, then used AI to help me set up reproduction steps in the Flask shell (e.g., constructing test data with specific dates for the streak bug, comparing raw table row counts against function output for the playlist bug).
- **Verification, not diagnosis:** In each case, I confirmed the root cause myself by tracing the code and running reproduction steps with real data before accepting the fix — for example, manually calculating `date(2026, 7, 5).weekday()` to confirm Python's weekday numbering before trusting any explanation of the streak bug.
- **Where I had to correct course:** Early on I mistakenly tried to run Python code directly in the PowerShell prompt instead of inside `flask shell`, which AI helped me recognize and correct.

## Codebase Map

**Main files and their roles:**
- `app.py` — Flask app factory and database setup. Initializes the app and the SQLAlchemy `db` instance that all models and services import.
- `models.py` — Defines all SQLAlchemy models: `User`, `Song`, `Playlist`, `Rating`, `ListeningEvent`, `Notification`, and `Tag`, plus three association tables (`friendships`, `song_tags`, `playlist_entries`). Notably, `playlist_entries` isn't a simple many-to-many join — it carries extra columns (`position`, `added_by`, `added_at`), which is what allows playlists to preserve song order and track who added each song.
- `routes/` — One file per resource area (`songs.py`, `playlists.py`, `users.py`, `feed.py`). Routes handle request parsing and JSON responses, but contain no business logic themselves — every route immediately delegates to a function in `services/`.
- `services/` — Where all business logic lives:
  - `streak_service.py` — Tracks and updates a user's consecutive-day listening streak.
  - `feed_service.py` — Builds the "friends listening now" / activity feed.
  - `search_service.py` — Handles song search.
  - `notification_service.py` — Creates and retrieves notifications when friends interact with a user's shared songs (playlist adds, ratings).
  - `playlist_service.py` — Playlist creation and retrieval, including ordered song lookups.
- `seed_data.py` — Populates the database with test users, songs, playlists, etc. for local development.
- `tests/` — Existing test files for streaks, search, and playlists.

**Data flow — a user rates a song:**

`POST /songs/<song_id>/rate` (in `routes/songs.py`) parses `user_id` and `score` from the JSON body and calls `notification_service.rate_song(user_id, song_id, score)`. That function:
1. Validates the score is between 1–5.
2. Looks up the `Song` and the rating `User` by ID.
3. Checks for an existing `Rating` row for that user/song pair (there's a unique constraint on `user_id` + `song_id`, so a user can only have one rating per song — rating again updates it rather than creating a duplicate).
4. Commits the rating.

The `notification_service` module is responsible for notifying users when their shared songs are interacted with by others. The working pattern is visible in `add_to_playlist()`: after committing the playlist change, it checks whether the person taking the action is different from the song's original sharer, and if so, calls `create_notification()`. Since rating a song has the same sharer-vs-actor relationship available, I'd expect `rate_song()` to follow the identical pattern.

There is no separate "ratings service" — rating logic and notification logic both live in `notification_service.py`, which was a little unexpected at first, since I initially assumed rating logic would live in its own file given how cleanly the other services are split by resource.

**Pattern noticed:** Every route file delegates immediately to a service function — routes never touch the database directly. Also, service functions consistently do their own existence checks (`if not X: raise ValueError(...)`) rather than relying on the route layer to validate IDs, and routes catch `ValueError` and convert it to a JSON error response with an appropriate status code.

## Root Cause Analyses

### Issue #5 — The last song in a playlist never shows up

**How you reproduced it:** Called `get_playlist_songs()` in a Flask shell against a seeded playlist with a known number of songs. The function returned one fewer song than the playlist actually contained, always excluding the last song by position.

**How you found the root cause:** Opened `services/playlist_service.py` and read `get_playlist_songs()` top to bottom. The function's docstring explicitly states it "returns all songs in the playlist," which contradicted the final line of the function.

**The root cause:** The return statement was `[song.to_dict() for song in songs[:-1]]`. The `songs` list was already correctly built and ordered by position via the query above it — but the `[:-1]` slice dropped the last element before returning, so the final song in any playlist was silently excluded regardless of playlist length.

**Your fix and side-effect check:** Removed the `[:-1]` slice so the full ordered `songs` list is returned. Verified the fix by comparing the row count from the `playlist_entries` table directly against the length of the list returned by `get_playlist_songs()` — they now match. Checked `get_playlist()` and `get_user_playlists()`, which don't touch this code path and were unaffected.

---

### Issue #4 — No notification when a friend rates your song

**How you reproduced it:** In a Flask shell, checked a song sharer's notifications (baseline), then called `rate_song()` as a different user on that sharer's song, then checked notifications again. The list was unchanged — no new notification was created despite the rating succeeding.

**How you found the root cause:** Compared `add_to_playlist()` and `rate_song()` side by side in `services/notification_service.py`. `add_to_playlist()` calls `create_notification()` after committing, checking that the song's sharer isn't the same person who performed the action. `rate_song()` has the identical sharer/actor relationship available (via `song.shared_by` and `user_id`) but never calls `create_notification()` anywhere in the function.

**The root cause:** `rate_song()` saves the `Rating` record and commits, but the function simply never generates a notification — there's no missing condition or typo, the notification-creation call was never written for this code path, unlike the matching pattern in `add_to_playlist()`.

**Your fix and side-effect check:** Added a check after the commit: if `song.shared_by != user_id`, call `create_notification()` with a `song_rated` type and a message using the rater's username and the song title. Verified by re-running the same reproduction steps — a new `song_rated` notification now appears, and the pre-existing `song_added_to_playlist` notification is untouched. Also confirmed updating an existing rating (rating the same song twice) still triggers the notification correctly, since the notification call sits outside the new-vs-existing rating branch.

---

### Issue #1 — My listening streak keeps resetting

**How you reproduced it:** In a Flask shell, set a test user's `last_listened_at` to Saturday, July 4, 2026 with `listening_streak = 5`, then called `update_listening_streak()` simulating a listen on Sunday, July 5 — exactly one day later. Instead of incrementing to 6, the streak reset to 1.

**How you found the root cause:** Read `update_listening_streak()` in `streak_service.py`. The increment branch was: `elif days_since_last == 1 and today.weekday() != 6:`. Confirmed via `date(2026, 7, 5).weekday()` that Python's `weekday()` returns 6 for Sunday. Traced the logic by hand for a Saturday→Sunday listen: `days_since_last == 1` is true, but `today.weekday() != 6` is false because the new listen falls on Sunday, so the condition fails and execution falls through to the `else` branch, resetting the streak.

**The root cause:** The increment condition required both "exactly one day has passed" AND "today is not Sunday." There is no valid reason a consecutive-day streak calculation should depend on the day of the week — the extra `today.weekday() != 6` clause caused any listen falling on a Sunday to be treated as a broken streak even when the user listened on truly consecutive days, incorrectly resetting the streak to 1 instead of incrementing it.

**Your fix and side-effect check:** Removed the `and today.weekday() != 6` clause, leaving the increment condition as simply `days_since_last == 1`. Verified the original bug no longer reproduces (Saturday→Sunday listen now correctly increments 5→6). Also tested a normal weekday consecutive increment (6→7), a multi-day gap reset (10→1 after a 5-day gap), and a same-day duplicate call (streak unchanged at 3) — all three behaved correctly, confirming the fix didn't disturb the reset or no-op logic paths.

## Commit History

![git log --oneline showing 3 fix commits](git-log-screenshot.png)