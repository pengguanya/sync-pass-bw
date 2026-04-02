# sync-pass-bw

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for incremental synchronization between [pass](https://www.passwordstore.org/) (the standard Unix password manager) and [Bitwarden](https://bitwarden.com/).

## The Problem

You use **Bitwarden** as your primary password manager (browser extension, mobile app) and **pass** for CLI access, scripting, or browser autofill via [browserpass](https://github.com/browserpass/browserpass-extension). Over time, the two stores drift apart:

- Passwords get updated in Bitwarden but not in pass
- Entry names don't match (Bitwarden says "GitHub", pass says `github.com`)
- Duplicate entries accumulate in both stores

[`pass-import`](https://github.com/roddhjav/pass-import) handles one-time bulk imports, but doesn't help with **ongoing sync** or **fuzzy matching** between differently-named entries.

## How It Works

This skill uses Claude's language understanding to **fuzzy-match** entries between the two stores — even when names differ. It extracts usernames and domains from pass directory paths, matches them against Bitwarden URIs and entry names, compares passwords, and reports the results.

Bitwarden is treated as the **source of truth**. The pass store is a deliberate subset.

## Install

In Claude Code:

```
/install-skill https://github.com/pengguanya/sync-pass-bw
```

## Prerequisites

- [Bitwarden CLI](https://bitwarden.com/help/cli/) (`bw`) — installed and logged in
- [pass](https://www.passwordstore.org/) (`pass`) — initialized with a GPG key
- [jq](https://jqlang.github.io/jq/) — for JSON processing
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)

## Usage

```bash
# Status report (read-only — shows what's synced and what differs)
/sync-pass-bw

# Compare and fix password mismatches (BW -> pass)
/sync-pass-bw sync

# Full analysis: sync + detect naming issues, duplicates, browserpass compatibility
/sync-pass-bw full

# Pass BW session key directly
/sync-pass-bw sync --session <KEY>
```

## What Each Mode Does

| Mode | Reads BW | Reads pass | Modifies pass | Modifies BW |
|------|----------|------------|---------------|-------------|
| `status` (default) | Yes | Yes | No | No |
| `sync` | Yes | Yes | Yes (with confirmation) | No |
| `full` | Yes | Yes | Yes (with confirmation) | No (suggests only) |

### Status Report Example

```
## Sync Status Report

### SYNCED (18 entries)
| Pass Path                          | BW Entry        |
|------------------------------------|-----------------|
| Github/github.com/user@email.com   | GitHub           |
| OpenAI/auth0.openai.com/user@work  | OpenAI           |
| ...                                | ...              |

### PW_DIFFERS (2 entries)
| Pass Path                    | BW Entry       | Pass pw_len | BW pw_len |
|------------------------------|----------------|-------------|-----------|
| Shopping/amazon.com/user     | Amazon          | 12          | 16        |

### Summary
- Total: 20 | Synced: 18 | Differs: 2 | Unmatched: 0
```

## Pass Store Compatibility

The skill auto-detects your pass directory structure. Common layouts that work:

```
# Flat
~/.password-store/github.com/username.gpg

# Categorized
~/.password-store/Social/github.com/username.gpg

# Deeply nested
~/.password-store/Personal/Dev/github.com/username.gpg
```

The skill extracts the **username** (last path segment) and **domain** (parent segment) for matching against Bitwarden.

## Security

- Passwords are **never displayed** in Claude's output — only password lengths are shown for comparison
- All password operations use pipe commands (`echo "$PW" | pass insert -f -e`)
- Bitwarden is **read-only** — the skill never modifies your BW vault
- Every change to pass requires **explicit user confirmation**
- Temp files are cleaned up after each run

## License

MIT
