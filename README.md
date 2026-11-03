# BooksCreateWithAi

![Views](https://hits.sh/github.com/RasimAghayev/BooksCreateWithAi.svg?label=views&color=0e75b6)


Personal Go programming book reading collection — chapter-level notes organized by difficulty level (L1–L5), plus tooling for tracking reading progress and managing Telegram book channels.

## What this repo is

A curated reading archive of Go programming books (and related web-development books), broken down chapter-by-chapter with per-chapter markdown notes. Tracks which books are started, completed, or in-progress, and uploads chapter summaries to Telegram channels (RA_GO, RA_JS, RA_ALL).

## Contents

| Directory | Description |
|---|---|
| `Books/` | Book chapters from multiple titles (e.g. "Let's Go Further" by Alex Edwards) |
| `books_read/` | Go programming books organized by level: L1 (Beginner) through L5 (Advanced), authors including William Kennedy, Sau Sheong Chang, Jon Bodner, Teiva Harsanyi, Mihalis Tsoukalos, Alex Rios, Huseyin Babal, Tapir Liu, Matt Butcher, Nathan Kozyra, John Arundel, Trevor James |
| `reader/` | Reading list tracker (`books.json` — 50+ books with status/pages/dates), `current_book.json`, `current_lets_go_further_2022_v1.json` |
| `scripts/` | Python utilities for TOC building (`build_toc*.py`, `build_toc_generic.py`), content conversion (`convert_raw.py`, `extract_pdf.py`, `torres_extract.py`), chapter folder creation, cheatsheet generation |
| `telegram/` | Telegram channel management: channel configs (RA_ALL, RA_GO, RA_JS), templates, Go-based uploader service (`cmd/uploader/`, `internal/`), SQL migrations |
| `.kilo/plans/` | Session plans (book reader agent, continue book2 processing) |
| `SYSTEM_PROMPT.md` | Agent system prompt for book-reader automation |

## Reading list (selected)

- Go in Action — William Kennedy et al. (2016, completed)
- Go Web Programming — Sau Sheong Chang (2016, completed)
- Let's Go — Alex Edwards (2023, in-progress)
- Know Go — John Arundel (2025)
- Learning Go — Jon Bodner (2024)
- The Power of Go Tests — John Arundel (2022)
- Go Programming B2P (beginner, completed)

See `reader/books.json` for the full list with status, page counts, and dates.

## Architecture style

Content archive + automation tooling. Not a web application. No HTTP server, no dependency manifest (`go.mod` exists only in `telegram/uploader/` as a standalone service). Data is stored as markdown files and JSON manifests. Telegram upload is a one-off Go service triggered manually, not a long-running service.

## Run instructions

- **Reading notes**: Browse `books_read/` by level/author/chapter. Each chapter is `index.md`.
- **Reading list**: Edit `reader/books.json` to update status/pages/dates; edit `reader/current_book.json` to set the active book.
- **TOC generation**: `python scripts/build_toc_generic.py` (regenerates chapter tables from actual files, not trust from commit messages).
- **Telegram upload**: `cd telegram/uploader && go run cmd/uploader/main.go` (requires Telegram bot token in environment — see `.gitignore`).

## Findings

- **No CI** — no GitHub Actions workflow, no `.github/workflows/`.
- **No LICENSE** — content usage terms not specified in repo.
- **No top-level dependency manifest** — `telegram/uploader/go.mod` exists for the uploader service only; chapter content is plain markdown.
- **Branch archaeology**: `git merge-base --is-ancestor` checked against the only remote branch (`master`) — no unmerged branches, no misleading-push-date pattern (pushed 2026-09-08 matches last commit 2026-09-08).
- **Credentials**: `.gitignore` excludes `.env` files from all Telegram channels (`telegram/channels/*/.env`), `uploads.json`, and database files. No credentials found in tracked files.
- **`reader/current_book.json` note**: "Go Programming B2P tamamlandı" (Azerbaijani: "completed") — the current book was set to null after completion, suggesting the reading list tracker is manually maintained.

## Scope

Documentation-only task per P2 README treatment: read actual source, write honest README, disclose findings. No source files modified, no code changes, no dependency updates.
