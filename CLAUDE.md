# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

javaenv is a Java version manager (like rbenv/nvm) written in pure Bash. It installs JDKs from Eclipse Adoptium and manages versions via shims and `.javaversion` files. No build system or external dependencies beyond curl and standard Unix tools.

## Key Files

- `javaenv` — Main CLI script (~350 lines of Bash). Contains all commands and shim generation logic.
- `install` — One-step installer that copies `javaenv` to `~/.local/share/javaenv/bin/` and symlinks to `~/.local/bin/`.
- `Formula/javaenv.rb` — Homebrew formula.

## Testing

```bash
test/run          # offline: fake curl (test/bin/curl) and a throwaway HOME
test/run --live   # also HEAD-checks every version `install --list` shows against Adoptium
```

`test/run` drives the real `javaenv` script and the shims it generates. The fake curl serves the release names in `test/fixtures/releases.txt` and returns a 404 for everything else. Add a case there when changing version parsing, version comparison, or anything that calls the Adoptium API. The Homebrew formula separately asserts `javaenv help` output.

## Architecture

**Version resolution:** `.javaversion` file lookup — shims walk up the directory tree from `$PWD`, falling back to `~/.javaversion`. The main CLI's `resolve_version()` only checks cwd and home (simpler than the shim version).

**Shim system:** `cmd_reshim()` generates wrapper scripts in `~/.local/bin/` for 25+ Java executables (java, javac, etc.). Each shim embeds its own `resolve_version()` that traverses parent directories. Shims detect and skip overwriting non-javaenv files.

**Adoptium API integration:** Uses `https://api.adoptium.net/v3/` for version listing and binary downloads. Versions come from `/v3/info/release_names`, whose names (`jdk-21.0.13.1+2`, `jdk-21+35`) are exactly what the download URL takes, so no version is rebuilt from JSON fields. That endpoint returns at most 20 names per page. Names are extracted with grep/sed to avoid requiring jq or python3.

**Platform detection:** `detect_os()` and `detect_arch()` map uname output to Adoptium API parameters. macOS JDK tarballs have a `Contents/Home` nesting that gets flattened during install.

**Storage layout:**
- `~/.local/share/java/<version>/` — Installed JDKs
- `~/.local/bin/` — Shim scripts
