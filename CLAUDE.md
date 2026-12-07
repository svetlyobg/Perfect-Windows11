# CLAUDE.md

## Repository Overview

`Perfect-Windows11` is a documentation repository containing practical Windows 11 registry tweaks and tips in `README.md`.

## Conventions

- **Bilingual README:** Keep the Bulgarian (`## Български`) and English (`## English`) sections in `README.md` synchronized with identical content.
- **Registry snippets:**
  - Use straight ASCII quotes (`"`) in `.reg` code blocks — never smart/curly quotes (`“`/`”`).
  - Double-check `reg add` commands for syntax errors and correct value types/data.
  - Note when an elevated Command Prompt (Run as Administrator) is required (`HKEY_CLASSES_ROOT`, `HKEY_LOCAL_MACHINE`) and when restarting Explorer or Windows is needed.
- **Safety & privacy:** Keep registry backup warnings prominent and do not commit personal, client, or machine-specific data.
- **Git commits:** Use the repo-local GitHub no-reply email (`git config --local user.email`) and omit `Co-Authored-By` trailers.
