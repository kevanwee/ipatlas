---
name: ipatlas
description: Compare intellectual property rules between Singapore, the United States and mainland China, compute cross-border filing deadlines and renewal dates, and list filing routes, each with its source and verification status. Use for "how do trade mark rules differ between SG and CN", "when does our Paris priority expire", "when is this mark due for renewal", or "should we file through Madrid".
---

# ipatlas

Answer cross-border IP questions from cited, dated records instead of memory.

## Before you start

- Run the `ipatlas` command; do not redo its work by hand. If the command is not found, ask the user before
  installing it from GitHub:
  `python -m pip install "ipatlas @ git+https://github.com/kevanwee/ipatlas.git"`.
  If it cannot be installed, say that the check was not run.
- Work only from files the user supplied or named. Never use an example from this skill's own folder
  as if it were the user's document.
- Run `ipatlas jurisdictions`. It covers Singapore (SG), the United States (US) and mainland China
  (CN). Tell the user at once if they need another country.

## Choose a command

| Question | Command |
|---|---|
| How do the rules differ? | `ipatlas compare trade_mark SG US CN -a term -a use_requirement` |
| What are the rules in one country? | `ipatlas brief SG trade_mark` |
| What is the source for one fact? | `ipatlas fact SG trade_mark.opposition` |
| When must we file or respond? | `ipatlas deadline priority CN 2026-03-13 --right trade_mark` (also `pct`, `opposition`, `madrid-refusal`) |
| When does it expire or renew? | `ipatlas term SG trade_mark --date filing_date=2020-03-01` |
| How long does copyright last? | `ipatlas copyright-term` (see `--help` for the categories) |
| Which filing routes are open? | `ipatlas routes trade_mark SG CN` |

`ipatlas attributes` lists what can be compared. For the law on an earlier date, put `--as-of` before
the command: `ipatlas --as-of 2024-01-01 compare ...`.

Confirm the event that starts a period, and its date, before computing a deadline. Show the whole
derivation, including cautions and extension limits.

## Rules

- Answer only from tool results. If the tool says "not recorded", say "not recorded".
- Repeat citations and verification flags. Do not summarise them away.
- Never fill a gap from memory, even when confident. Name the gap and suggest where to look.
- Exit code 3 means the date cannot be computed, usually because an office calendar is missing. Report
  that. Do not estimate, and do not use `--allow-projected` unless the user accepts that the date may be
  wrong.
- Never draft, send, file or record anything on the user's behalf without confirmation.
- The tool does not cover fees, clearance searches or whether two marks are similar.

**Report:** the answer, the table or derivation, each source with its status, and which points need
checking against the official text or with local counsel.
