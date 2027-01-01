#Day 01: GitHub pages Setup & Linux Core Commands

## What I Completed Today
- Cloned `DevOps` repository locally using Git Bash.
- Configured Jekyll `_config.yml` and created `index.md`.
- Authenticated with a Github personal Access Token (PAT) and pushed to `main`.
- Published my live portfolio site on Github pages.

## Core Linux Commands Practiced
- `pwd` - print working directory.
- `ls -la` - list all files including hidden ones with permissions.
- `cd <dir>` - change directory.
- `mkdir -p <path>` - create nested directories.
- `cat <file>` - view file contents. 

## Extended `sed` Practice
- **Ranges & selective print:** `sed -n '2,4p'`, range match `/db-timeout/,/retry-success/p`, `1d`, `$p`.
- **Line deletion:** Filtered `INFO`, blank/whitespace lines (`/^[[:space:]]*$/d`), and comments (`/^[[:space:]]*#/d`).
- **Replacements & delimiters:** Case-insensitive `gI`, token redaction with backreferences (`-E`), field swap, and `|` delimiter for paths.
- **Insert/append & backup:** Header/footer (`1i`, `$a`), chained `-e` edits, and safe in-place edit with backup (`-i.bak`).
