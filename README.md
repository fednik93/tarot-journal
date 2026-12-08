# Tarot Journal

A Python application core for a tarot-themed journaling service, designed as a foundation for a future Telegram bot. This personal project explores domain modelling, relational persistence and automated testing.

## Features

- A deck of 22 Major Arcana cards with upright and reversed meanings (currently in Russian).
- Configurable spreads with named positions and random card selection without duplicates.
- SQLite persistence for readings, questions, notes and ordered cards.
- Retrieval of individual readings and user-specific reading history.
- Automated tests for domain objects, deck construction, generation and storage.

## Architecture

| Module | Responsibility |
| --- | --- |
| `src/cards.py` | Domain models for cards, spreads and readings |
| `src/deck.py` | Deck construction |
| `src/generator.py` | Random spread generation |
| `src/storage.py` | SQLite schema and persistence operations |
| `src/main.py` | Experimental local entry point |
| `tests/` | Automated tests |

## Run the tests

From the repository root, using Python 3:

```sh
python -m venv .venv
# Activate the virtual environment for your platform.
python -m pip install pytest
python -m pytest -q
```

The storage tests use temporary databases rather than relying on existing user data.

## Current status

Work in progress. The domain and persistence layers are implemented. The Telegram integration is planned, not yet implemented. The experimental entry point currently expects an existing reading in the local database; the test suite is the recommended starting point for exploring the code.
