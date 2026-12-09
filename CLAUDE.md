# Global Instructions

## Repo instructions

- Before reading or changing code in a repository, read the `AGENTS.md` and `CLAUDE.md` at its root
  (and in the subdirectory you're working in), and follow them. Repos under `~/champ` are separate
  git repositories, so check each one you touch.

## Changing code

- Only change what was asked. If something nearby looks wrong, mention it rather than fixing it.
- Reuse and extend existing code and patterns before writing new ones. If a new pattern replaces an
  old one, remove the old one.
- When fixing a bug, find the cause and fix it in the existing implementation. No monkey patching.

## Environment & data

- Never read or overwrite a `.env` file without asking first.
- Mock or fake data belongs only in tests, never in code that runs in dev or prod.
- Prefer running commands directly over writing script files.
