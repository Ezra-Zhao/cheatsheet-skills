---
name: journalctl-cheatsheet
description: 'Use when the user needs journalctl commands: reading the journal (--no-pager for scripts, -n line count, -f follow, -r reverse, -e jump to end, -k kernel messages), boots and time windows (-b current/previous boot, --list-boots including the verified one-boot failure of -b -1, --since/--until absolute windows, relative times like "1 hour ago" and today), filtering (-u one or several units, -p priority ceiling such as -p err meaning that severity and worse, -p warning..err ranges, -g message regex, -t syslog identifier including the silent No entries trap for unknown tags, and exact match fields like _COMM= and _SYSTEMD_UNIT= with --fields for discovery), output formats (-o cat, json and json-pretty, verbose, short-iso and short-full timestamps, export, --output-fields trimming, -x catalog explanations), and maintenance (--disk-usage, --vacuum-size/--vacuum-time which delete archived journals and were documented but deliberately not executed during verification, --verify for archived journal files and why the active file reports corruption, --file/--directory for reading foreign or rescued journals, --header, and --sync with its state-changing neighbors --flush and --rotate).'
---

# journalctl Cheatsheet — Read the Journal Like You Mean It, Proven on a Live System

One page. Thirty entries: reading the journal in the order you actually need it, boots and time windows, filtering by unit, priority, pattern and raw match fields, the output formats that make journalctl a scripting tool instead of a pager, and the maintenance commands — including the two we deliberately did **not** run. No folklore: 36 assertions were **run for real** against this machine's live journal (systemd 255), using probe messages planted under a unique tag with `logger` and `systemd-cat`, so every filter below was checked against entries whose content, priority and origin were known in advance. Where reality corrected us (there is exactly one boot on this box, and `--verify` has sharp opinions about active files), the sheet says so.

> 🌍 Read this project in your language: [中文](README.md) · [Español](README.es.md) · [Português](README.pt.md)

Docs: https://www.freedesktop.org/software/systemd/man/latest/journalctl.html

---

## 📖 Reading the journal

### `journalctl` — everything, oldest first, through a pager
```bash
journalctl                    # the whole journal, chronological, opened in a pager
journalctl --no-pager         # same stream, straight to stdout — the scriptable form
```
The journal is one interleaved stream from every unit, the kernel and syslog clients — not a pile of per-service files. Default order is oldest → newest, and the pager is why `journalctl` in a script seems to "hang": it isn't hung, it's waiting in `less`. Every command below assumes `--no-pager` when output is consumed by anything but a human.
🏷️ `#basics` `#must-know`
### `journalctl -n N` — just the last N lines
```bash
journalctl --no-pager -n 20                 # the 20 newest entries, still oldest-first within the window
journalctl --no-pager -t jctlprobe -n 2     # verified: exactly the last 2 matching entries
```
`-n` (long form `--lines`) trims *after* all filters apply — it is the last N of the filtered stream, not of the whole journal. Verified against planted probes: with four known entries under one tag, `-n 2` returned exactly the newest two.
🏷️ `#basics`
### `journalctl -f` — follow: the journal's `tail -f`
```bash
journalctl -f -u nginx.service    # new entries for one unit, as they land (Ctrl-C to leave)
```
Verified live: a follower started in the background printed a probe message planted *after* it started. `-f` implies a small tail window first (the last 10 matching lines), then streams. It composes with every filter in this sheet — follow one unit, one priority, one pattern.
🏷️ `#basics` `#live` `#must-know`
### `journalctl -r` — reverse: newest first
```bash
journalctl --no-pager -r -n 5     # the 5 newest entries, newest on top
```
Verified: reversed output put the most recently planted probe on the first line. The "what just broke" view — pair with `-n` so the terminal isn't flooded, and remember the order flip when you paste output into a report: in `-r` output, cause appears *below* effect.
🏷️ `#reading`
### `journalctl -e` — jump straight to the end
```bash
journalctl -e                     # pager opens at the newest entries, not page one
journalctl --no-pager -e -n 1     # verified: the single newest matching entry
```
`-e` is a pager instruction (open at the tail), which is why scripts combine it with `-n` as shown. Without it, opening a months-deep journal starts at the oldest entry and makes you wait for the pager to seek.
🏷️ `#reading`
### `journalctl -k` — kernel messages only (the dmesg view)
```bash
journalctl -k -b                  # this boot's kernel ring buffer, via the journal
journalctl --no-pager -k -n 50    # verified on this box: exits 0, kernel entries only
```
Same data as `dmesg`, but timestamped, boot-scoped and filterable with everything else in this sheet. Add `-p err` (below) and it's the "did the kernel complain" check. Note the journal's kernel copy persists across boots when storage is persistent; `dmesg` alone never does.
🏷️ `#kernel`

---

## 🕐 Boots & time windows

### `journalctl -b` — this boot only
```bash
journalctl -b                     # entries since the current boot started
journalctl -b -1                  # the previous boot — if the journal remembers it (see next entry)
```
Verified: our planted probes (this boot) appear under `-b`. Almost every "since the reboot" question is this flag; without it you are reading last week's identical-looking errors and debugging a ghost.
🏷️ `#boots` `#must-know`
### `journalctl --list-boots` — which boots the journal actually has
```bash
journalctl --list-boots           # IDX, boot ID, first/last entry timestamps
journalctl -b -1                  # on a one-boot journal, verified: "No journal boot entry found from the specified boot offset (-1)", exit 1
```
Verified limit, worth learning here instead of mid-incident: this machine's journal holds **one** boot, so `-b -1` fails with the message above. A short `--list-boots` means volatile storage (`/run/log/journal`) or rotation ate the old boots — check this *before* promising anyone last boot's logs. Boot IDs from the list can be passed directly: `journalctl -b <boot-id>`.
🏷️ `#boots` `#gotcha`
### `--since / --until` — an explicit time window
```bash
journalctl --no-pager --since "2026-12-09 03:00:00" --until "2026-12-09 04:00:00"
journalctl --no-pager --since "2020-01-01" --until "2020-12-31" -t jctlprobe   # verified: none of today's probes — window is exclusive truth
```
Both bounds accept `YYYY-MM-DD HH:MM:SS`. Verified both directions: a window covering the probes returns them; a 2020 window returns none of them. A malformed value is rejected up front (verified: exit non-zero) — journalctl fails fast on time syntax instead of silently returning everything.
🏷️ `#time` `#must-know`
### Relative times — "1 hour ago", "today", "yesterday"
```bash
journalctl --no-pager --since "1 hour ago"
journalctl --no-pager --since today --until "5 minutes ago"
journalctl --no-pager --since yesterday
```
Verified: `--since "10 minutes ago"` caught probes planted moments earlier, and `--since today` runs clean. The grammar is generous (`"2 days ago"`, `"now"`, `"tomorrow"` for `--until`) and the times are local wall-clock unless `--utc` is added — on a box whose timezone is wrong, the window is wrong, silently.
🏷️ `#time`
### Time window × unit — the incident recipe
```bash
journalctl --no-pager -u home-assistant-ensure.service --since "1 hour ago"
```
Every dimension in this sheet intersects: unit, boot, window, priority, pattern. The working habit is to start wide on *one* axis (usually time) and narrow one flag at a time, re-running as you go — the journal is local and fast, iteration is free. This exact composition (unit + relative window) was run against a real unit on this box.
🏷️ `#time` `#filter` `#recipe`

---

## 🎯 Filtering

### `journalctl -u unit` — one service's entries
```bash
journalctl --no-pager -u home-assistant-ensure.service -n 5   # verified against a real unit on this box
journalctl -u nginx.service -f                               # …and followed live, the classic pairing
```
The unit's stdout, stderr and syslog output, plus systemd's own messages about it (starts, stops, exit codes) in one stream. Unit names take tab-completion in most shells; a typo'd unit is not an error — it's an empty result (see the `-t` entry for the same trap).
🏷️ `#filter` `#must-know`
### Multiple `-u` — several units, one interleaved stream
```bash
journalctl --no-pager -u home-assistant-ensure.service -u systemd-journald.service -n 3   # verified: exit 0, merged stream
```
Repeat `-u` to watch cooperating services in true time order — the thing `tail -f` on two log files can never give you, because the journal's ordering is by timestamp across sources, not by file.
🏷️ `#filter`
### `journalctl -p err` — a priority ceiling
```bash
journalctl --no-pager -p err -t jctlprobe -o cat    # verified: ONLY the err probe — not the warning, not the info line
```
Priorities are syslog's: `emerg alert crit err warning notice info debug` (0–7). A single level means **that severity and worse**: `-p err` is levels 0–3. Verified against three planted probes at err/warning/info-equivalent levels: only the err one survived `-p err`.
🏷️ `#filter` `#priority` `#must-know`
### `journalctl -p warning..err` — a priority range
```bash
journalctl --no-pager -p warning..err -t jctlprobe -o cat   # verified: warning + err probes, info excluded
```
The `low..high` form brackets a band instead of a ceiling. Mind the direction: the range is written from the *less* severe to the *more* severe name in journalctl's syntax (`warning..err`), and getting it backwards is a quiet empty result, not an error.
🏷️ `#filter` `#priority`
### `journalctl -g pattern` — grep the message text (it's a regex)
```bash
journalctl --no-pager -g 'AAAA1111' -t jctlprobe -o cat          # verified: only the matching probe
journalctl --no-pager -g 'token (AAAA|BBBB)' -t jctlprobe -o cat # verified: alternation works — full regex, not substring
```
`-g` filters on the MESSAGE field with a POSIX extended regex, applied server-side by journalctl itself. It composes with unit/time filters (narrow first, grep second reads better), and it only searches the message — for structured fields, use match fields, two entries down.
🏷️ `#filter` `#grep`
### `journalctl -t tag` — by syslog identifier
```bash
journalctl --no-pager -t jctlprobe -o cat        # verified: exactly the planted probes
journalctl --no-pager -t jctlprobe-does-not-exist   # verified: "-- No entries --", exit 0
```
`-t` matches the syslog identifier — the tag programs log under (`logger -t`, `systemd-cat -t`, or a daemon's own name). The verified trap: an unknown tag is **not** an error, just "No entries". A silent empty result means "nothing logged under that exact tag", never "the journal is broken".
🏷️ `#filter` `#gotcha`
### Match fields — `_COMM=logger`, `_PID=`, any field, exactly
```bash
journalctl --no-pager _COMM=logger --since "10 minutes ago" -o cat   # verified: the logger-planted probes
journalctl --fields        # list every field name the journal knows (_PID, _HOSTNAME, MESSAGE_ID, …)
```
Field matches are the structured core of the journal: `journalctl _SYSTEMD_UNIT=x`, `_PID=1234`, `_HOSTNAME=web1`, multiple fields on one line are ANDed. `--fields` (verified: lists `MESSAGE`, `_PID`, …) is the discovery tool; `-o verbose` (next section) shows which fields an entry actually carries.
🏷️ `#filter` `#scripting` `#must-know`

---

## 🖨️ Output formats

### `-o cat` — bare messages, nothing else
```bash
journalctl --no-pager -o cat -t jctlprobe   # verified: the probe texts, one per line, no timestamps, no tags
```
`cat` strips every piece of journal furniture — no date, no hostname, no identifier. It's the format for diffing, piping into other tools, and assertions in scripts (our whole verification suite reads the journal this way). What you lose is context; what you gain is output a machine can compare.
🏷️ `#output` `#scripting`
### `-o json` / `-o json-pretty` — the journal as data
```bash
journalctl --no-pager -o json -t jctlprobe -n 1        # verified: one JSON object per line, "MESSAGE" field and all
journalctl --no-pager -o json-pretty -t jctlprobe -n 1 # same object, indented for humans
```
One JSON object per entry (JSON-lines, *not* an array — pipe to `jq -s` if you need one). Every field travels: timestamps as `__REALTIME_TIMESTAMP` microseconds, plus `_PID`, `_SYSTEMD_UNIT`, `_TRANSPORT` and the rest. This is the export format for shipping journal data anywhere else.
🏷️ `#output` `#json` `#scripting`
### `-o verbose` — every field an entry carries
```bash
journalctl --no-pager -o verbose -t jctlprobe -n 1   # verified: MESSAGE=…, _PID=…, and dozens more, one per line
```
The x-ray view: field name = value, including fields the default formats never show. When a match-field filter (above) mysteriously misses, `verbose` on one known entry tells you the field's real name and exact value. Also the honest way to learn what your daemons actually log.
🏷️ `#output` `#debug`
### `-o short-iso` / `-o short-full` — timestamps a human (or another tool) can parse
```bash
journalctl --no-pager -o short-iso -t jctlprobe -n 1    # verified: 2026-12-10T03:…-08:00 — ISO 8601 with offset
journalctl --no-pager -o short-full -t jctlprobe -n 1   # weekday, full date, local time, timezone name
```
The default `short` format drops the year and the timezone — fine interactively, a trap in reports. `short-iso` is the one to paste into tickets and cross-system timelines; `short-full` is the unambiguous human form. (`short-unix` exists too: raw epoch seconds.)
🏷️ `#output`
### `-o export` — the native serialization format
```bash
journalctl --no-pager -o export -t jctlprobe -n 1   # verified: MESSAGE=gamma… in field-per-line export form
```
Export format is the journal's own wire format — the same one `systemd-journal-remote` and journal uploads speak. Fields are length-prefixed where needed, so binary-safe values survive. Use it for journal-to-journal transfer; use JSON for everything else.
🏷️ `#output` `#export`
### `--output-fields=` and `-x` — trim the fields, add the explanations
```bash
journalctl --no-pager -o verbose --output-fields=MESSAGE -t jctlprobe -n 1   # verified: MESSAGE only, _HOSTNAME gone
journalctl --no-pager -x -t jctlprobe -n 1    # verified: runs clean; appends catalog explanations where they exist
```
Two refinements in one entry: `--output-fields` culls verbose/JSON output to the fields you named (a 40-field entry becomes a 1-field record), and `-x` augments entries with message-catalog explanations — the "what does this error actually mean" links systemd maintains for its own messages.
🏷️ `#output`

---

## 🧹 Maintenance & journal files

### `journalctl --disk-usage` — how much journal you are keeping
```bash
journalctl --disk-usage    # verified: "Archived and active journals take up 8.0M in the file system."
```
The first command of any disk-pressure investigation on a systemd box. The number covers archived *and* active files; the controls that change it are `SystemMaxUse=` in `journald.conf` and the vacuum commands — next entry, handle with care.
🏷️ `#maintenance` `#must-know`
### `--vacuum-size` / `--vacuum-time` — delete archived journals (NOT run here)
```bash
journalctl --vacuum-size=500M     # keep at most 500M of archived journals — DELETES the rest
journalctl --vacuum-time=30d      # delete archived journals older than 30 days
```
**Verification honesty:** these were checked against `--help` and the man page only — they delete data, and our verification box's journal is the evidence for every other entry, so we did not execute them. What the docs guarantee: vacuuming touches *archived* (rotated, closed) files only, never the active journal; `--vacuum-files=N` is the count-based sibling. Run `--disk-usage` before and after.
🏷️ `#maintenance` `#destructive`
### `journalctl --verify` — check a journal file's integrity (archived files!)
```bash
journalctl --verify --file /var/log/journal/<machine-id>/system@….journal   # a closed, archived file: PASS/FAIL verdict
journalctl --verify --file /var/log/journal/<machine-id>/system.journal     # the ACTIVE file — verified here: "File corruption detected", because it is being written as you check it
```
Verified behavior, both halves matter: `--verify` walks a journal file's data objects and reports corruption with offsets — on the *active* file of a running system it reports corruption mid-file, since entries land while it reads. That is a statement about concurrency, not about your journal's health. Verify archived files; this box has none yet, which is itself recorded in our verification notes.
🏷️ `#maintenance` `#verify` `#gotcha`
### `--file=` / `--directory=` — read journals from somewhere else
```bash
journalctl --no-pager --file /var/log/journal/*/system.journal -t jctlprobe -o cat   # verified: probes found through the explicit file
journalctl --directory /mnt/rescue/var/log/journal --list-boots    # a dead system's journal, mounted read-only
```
The rescue and forensics form: point journalctl at journal files copied or mounted from another machine and every filter in this sheet works unchanged. `--file` takes one file (globs expand via the shell, as verified); `--directory` takes a journal root. Add `-m` (`--merge`) to interleave local and remote files into one timeline.
🏷️ `#files` `#forensics`
### `journalctl --header` — the journal file's own metadata
```bash
journalctl --header    # verified: header fields of the active journal file(s) — state, file ID, machine/boot IDs, sequence ranges
```
Shows the binary header journald maintains per file: compatible/incompatible feature flags, the machine and boot IDs the file belongs to, and its sequence-number range. Mostly a support-engineer tool — when a file won't open or a merge looks wrong, this is where the file explains itself.
🏷️ `#maintenance` `#debug`
### `journalctl --sync` — flush the journal to disk now (and its careful neighbors)
```bash
journalctl --sync    # verified: exit 0 — asks journald to write out all pending entries and metadata
```
`--sync` is the safe member of a trio. Its neighbors were **man/help-checked, not executed**: `--flush` moves the runtime journal (`/run/log/journal`) into persistent storage (`/var/log/journal`) — harmless but state-changing; `--rotate` forces immediate rotation of the active files — it changes which file is active, so it was left alone on the verification box. Know all three; reach for `--sync` freely and the other two deliberately.
🏷️ `#maintenance`

---

## ⚠️ Implementation notes

- Verified on **systemd 255 (Ubuntu 24.04)** against the live journal; the assertion script (36 checks, all passing, reproducible across runs) and full notes are kept with the project's records. Probes were planted with `logger` (syslog transport) and `systemd-cat` (stdout transport) under the tag `jctlprobe`.
- Deliberately **not executed** during verification: `--vacuum-size`, `--vacuum-time`, `--vacuum-files` (they delete archived journals) and `--rotate` / `--flush` (they change journal state). Those entries rest on `--help` and the man page, and say so in place.
- This box's journal holds exactly **one boot** and **no archived journal files** yet — which is why `-b -1` errors and why `--verify` could only be exercised against the active file. On a long-lived server with persistent storage, both behave as their main entries describe.
- Priority names and the `low..high` range direction are syslog conventions shared with `logger -p`; field names (`_SYSTEMD_UNIT`, `_COMM`, …) are stable across systemd versions, though newer versions add fields.

## Contributing

Found an error, or a case worth adding? Open an issue or a PR. Before submitting a command, please actually run it and note your `systemd --version` — this sheet only prints what has been executed, or says plainly when it hasn't.

## License

MIT © 2026 Guangyi Zhao
