# PR Response Doc — CineLog Watchlist Feature

## AI Usage
<!-- Fill in at the end — how you used AI tools during this project -->

## Comment 1 — Rename
**What I did:**
I renamed save_to_watchlist() to add_to_watchlist() in services/watchlist_service.py to follow the project's existing verb_to_noun naming convention. I also updated the import and function call in routes/watchlist/watchlist.py.
**How I verified:**
I searched the project for all references to save_to_watchlist to confirm that there were no remaining call sites using the old function name. I also ran the full test suite with pytest tests/ -v to verify that the rename did not break existing functionality.

## Comment 2 — Deduplication
**What I did:**
I added deduplication logic to add_to_watchlist() by following the existing pattern used by add_to_collection() in services/collection_service.py. Before creating a new watchlist entry, the function now checks whether an entry with the same user_id and film_id already exists. If a matching entry is found, the function raises the appropriate duplicate-entry exception instead of inserting another record.

**How I verified:**
I compared the new watchlist logic with the existing deduplication pattern in add_to_collection() to ensure consistency with the rest of the codebase. I also ran the full test suite with pytest tests/ -v to verify that the change did not break existing behavior.

## Comment 3 — Missing test
**What I did:**
I created tests/test_watchlist.py and added a test that verifies add_to_watchlist() raises FilmNotFoundError when the provided film ID does not exist.

**How I verified:**
I used test_add_to_collection_nonexistent_film_raises in tests/test_collection.py as the model and followed the same fixture and assertion structure. I ran pytest tests/test_watchlist.py -v to verify the new test passes, followed by pytest tests/ -v to confirm the full test suite still passes.

## Comment 4 — Default visibility
**My position:**
**Reasoning:**
**Tradeoff acknowledged:**

## Comment 5 — Sort order
**My position:**
**Reasoning:**
**Engagement with reviewer's point:**

## Comment 6 — Rebase
**What conflicted:**
**How I resolved it:**
**How I verified no conflict remains:**

## PR Description
<!-- Written at the end — feature overview, design decisions, manual testing steps -->