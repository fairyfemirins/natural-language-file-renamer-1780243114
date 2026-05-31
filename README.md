# natural-language-file-renamer

[![PyPI version](https://badge.fury.io/py/natural-language-file-renamer.svg)](https://badge.fury.io/py/natural-language-file-renamer)

A CLI tool to rename files using natural language expressions (e.g., `"today's date + original name"`).

## Features
- Rename files using natural language (e.g., `"today's date + original name"`).
- Supports date, regex, case, and sequential transformations.
- Dry-run mode for previewing changes.
- Cross-platform (Linux, macOS, Windows).

## Installation
```bash
pip install --user natural-language-file-renamer
```

## Usage
```bash
nlrename "today's date + original name" *.txt
nlrename "sequential + original name" *.jpg
nlrename "uppercase" *.md
nlrename "regex:foo->bar" *.txt
```

## Examples
```bash
# Rename all .txt files to include today's date
nlrename "today's date + original name" *.txt

# Rename all .jpg files sequentially (e.g., 001.jpg, 002.jpg)
nlrename "sequential + original name" *.jpg

# Convert all .md filenames to uppercase
nlrename "uppercase" *.md

# Replace "foo" with "bar" in all .txt filenames
nlrename "regex:foo->bar" *.txt
```

## Note
This repository was published under `fairyfemirins/natural-language-file-renamer-1780243114` due to namespace restrictions in cron mode. See [TRANSFER.md](TRANSFER.md) for transfer instructions.

## License
MIT