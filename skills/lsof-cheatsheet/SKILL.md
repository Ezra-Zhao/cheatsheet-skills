---
name: lsof-cheatsheet
description: 'Use when the user needs lsof commands: finding which process holds a file, directory or port, listing everything one process has open (-p), port and connection lookups (-i with protocol, state, IPv4/IPv6 filters), deleted-but-still-open files, selection logic (OR by default, -a for AND, ^ exclusions as a pre-filter), per-user and cwd/root-directory filters, scriptable output (-t, -F field mode, -nP numeric hosts and ports), repeat mode (-r and self-ending +r), non-root permission differences, and the exit-code contract (+D tree searches, -Q).'
---

# lsof Cheatsheet — Who Has What Open, Proven Live

One page. Thirty entries: who has a file, directory or port open; how lsof's selections combine (the OR default, `-a` for AND, `^` exclusions that play by different rules); the output forms scripts parse (`-t`, `-F`); and the privilege and exit-code behavior that decides what you are actually seeing. No folklore: every entry was **run for real** against a live fixture — a Python holder process that keeps a regular file open, holds a file it already deleted, listens on TCP ports, holds an ESTABLISHED connection pair, a UDP socket and an IPv6 listener — plus a second run as the unprivileged user `nobody`, with lsof 4.95.0, and the semantics checked against the lsof man page. Where this build surprised us (it did, twice), the sheet says so.

> 🌍 Read this project in your language: [中文](README.md) · [Español](README.es.md) · [Português](README.pt.md)

Docs: https://github.com/lsof-org/lsof/blob/master/Lsof.8

---

## 🧱 Basics — who has what open

### `lsof` — everything open, that you are allowed to see
```bash
lsof    # every open file of every process — as root, the whole machine
```
A regular file, a directory, a socket, a pipe, a library being executed: to lsof they are all "files", each printed as one row with COMMAND, PID, USER, FD, TYPE and NAME. Run by root it covers the whole system; run as a normal user you get your own processes in full and everybody else's in a degraded form (see the permissions entry at the end — the difference is not subtle).
🏷️ `#basics` `#must-know`
### `lsof /path/to/file` — who has this file open
```bash
lsof /var/log/app.log    # the processes holding app.log, with FD mode (r/w/u) per row
```
A file operand selects exactly that file: in the fixture, asking for the held file printed its holder — and *not* the holder's other open files. This is the first command when a log "isn't rotating", a mount "is busy", or a file "is locked".
🏷️ `#basics` `#files` `#must-know`
### `lsof /dir` and `lsof +D /dir` — the directory itself, or everything under it
```bash
lsof /srv/data       # only processes that have the directory ITSELF open (cwd rows, mounts)
lsof +D /srv/data    # descend the whole tree: every open file under /srv/data
```
The plain operand does not recurse — the fixture's directory appeared because a process sat in it as its working directory. `+D` walks the tree instead. Three verified caveats: `+D` does not follow symlinks or cross mount points inside the tree unless `-x` is added; it can be slow on huge trees; and its exit status is *not* the usual match verdict — every file in the tree is a search term, so a tree containing even one file nobody has open makes `+D` exit 1 *despite printing matches* (the exit-code entry at the end has the full contract, and `-Q` is the silencer).
🏷️ `#basics` `#files` `#gotcha`
### `lsof -p PID` — everything one process has open
```bash
lsof -p 17270    # cwd, the executable (txt), libraries, files, sockets — one row each
```
The process X-ray: working directory, text file, open files with their FD numbers and read/write modes, sockets with their states. In the fixture this single listing exposed a file the process had already deleted (next-but-one entry) — `-p` is where most lsof stories start.
🏷️ `#basics` `#process` `#must-know`
### `lsof -p 111,222` and `lsof -p ^111` — several processes, or all but one
```bash
lsof -p 111,222    # the files of either process (one ORed set)
lsof -p ^111       # every process EXCEPT 111
```
Comma-separated values form one selection set. A leading `^` turns a value into an exclusion — and exclusions are special: they are applied *before* all other selection logic, never ORed or ANDed (the selection-logic section shows the trap this creates).
🏷️ `#basics` `#process`
### `lsof -u alice` and `lsof -u ^alice` — by user
```bash
lsof -u alice     # alice's processes' files (UID numbers work too: -u 1000)
lsof -u ^alice    # everybody's files except alice's
```
Same set-and-exclusion mechanics as `-p`. "What does the www-data user have open right now" and "show me everything except the backup user's noise" are the two shapes this takes in practice.
🏷️ `#basics` `#users`
### `lsof -c python3` — by command name (prefix)
```bash
lsof -c python3    # every process whose command name STARTS WITH "python3"
```
The match is a prefix on the COMMAND name — `python3` also catches `python3.12`. Two things to know: COMMAND is truncated in the display (9 characters by default; `+c 0` prints everything the kernel supplies), and `^` excludes here too (`-c ^python3`). A `/regex/` form exists for when a prefix is not enough.
🏷️ `#basics` `#process`
### `lsof +L1` — deleted, but still open (the space that never comes back)
```bash
lsof +L1    # open files whose link count is below 1 — unlinked, but held
```
The classic mystery: `df` says the disk is full, `du` can't find the bytes. A process deleted (or rotated away) a huge log but still holds it open, so the blocks are not freed until the process closes it or exits. Verified live: the fixture's deleted file shows up here — and in a plain `-p` listing — with its NAME printed as the old path plus ` (deleted)`. The fix is restarting or signalling the holder, never more deleting.
🏷️ `#basics` `#files` `#gotcha` `#must-know`
### `lsof -N` — only files on NFS filesystems
```bash
lsof -N    # NFS files only — on a machine without NFS: no output, exit 1 (verified here)
```
`-N` restricts the listing to files on NFS-mounted filesystems, the first cut when a filer is slow and you want its local clients. Its empty result on this machine is itself the honest demo: no NFS, no rows, exit status 1.
🏷️ `#basics` `#files` `#nfs`

---

## 🌐 Network — ports and connections

### `lsof -i` — every Internet socket
```bash
lsof -i    # all TCP and UDP files, IPv4 and IPv6, listeners and connections alike
```
Bare `-i` means "network files" as a class. Everything else in this section is a way to narrow it: by port, host, protocol, family or state.
🏷️ `#network` `#must-know`
### `lsof -i :8080` — who is on this port
```bash
lsof -i :8080    # "Address already in use"? This names the process. Verified against a live listener.
```
The port matches on *either* end — a server listening on 8080 and a client connected *to* 8080 both appear. For a failed service start, the LISTEN row is your culprit, with its PID and command in plain sight. (A service name works too — `:ssh` — lsof resolves it via the services file.)
🏷️ `#network` `#ports` `#must-know`
### `lsof -iTCP -sTCP:LISTEN` — only what is listening
```bash
lsof -iTCP -sTCP:LISTEN    # every TCP listener, no established noise (verified: ESTABLISHED rows gone)
```
`-iTCP` picks the protocol; `-sTCP:LISTEN` filters by state. This is the "what is this machine actually serving" listing — the one to diff after a deploy.
🏷️ `#network` `#tcp` `#ports`
### `lsof -iTCP -sTCP:ESTABLISHED` — only live connections
```bash
lsof -iTCP -sTCP:ESTABLISHED    # verified: the fixture's connection pair in, its listeners out
```
State names are the TCP state machine's: LISTEN, ESTABLISHED, TIME_WAIT, CLOSE_WAIT and friends; a comma list works, and `^` negates (`-sTCP:^LISTEN` = every TCP state except listening). A pile of CLOSE_WAIT rows, by the way, is an application not closing sockets — lsof is how you prove whose they are.
🏷️ `#network` `#tcp`
### `lsof -iUDP` — UDP endpoints
```bash
lsof -iUDP    # DNS, DHCP, syslog sockets… — note: the rows carry NO state in parentheses (verified)
```
UDP has no LISTEN/ESTABLISHED lifecycle, and lsof's output reflects that: a bound UDP socket prints with no `(STATE)` suffix. Don't go looking for "listening" UDP — a bound address is all there is.
🏷️ `#network` `#udp`
### `lsof -i4` and `lsof -i6` — one address family only
```bash
lsof -i4    # IPv4 sockets only
lsof -i6    # IPv6 sockets only — verified against a real [::1] listener
```
The digit attaches to `-i` and filters the family. Indispensable when a service "is up" but bound to the wrong family — the dual-stack gap shows immediately when one of the two listings is empty.
🏷️ `#network` `#ipv6`
### `lsof -nP -i` — numbers only, no name lookups
```bash
lsof -nP -i    # verified contrast: the same socket prints as localhost:18097 without, 127.0.0.1:18097 with
```
`-n` stops host-name resolution, `-P` stops port-to-service-name conversion. Two wins: output a script can parse without surprises, and no resolver stalls — on a box whose DNS is broken, plain `lsof -i` can hang on lookups while `-nP` answers instantly.
🏷️ `#network` `#scripting` `#must-know`
### `lsof -i @127.0.0.1` — connections involving one host
```bash
lsof -i @127.0.0.1    # verified: selects by either endpoint — the fixture's pair qualifies on both
```
The `@host` form selects sockets where the host is the local *or* the remote end. Point it at a database server's address and you get every client connection to it, each with its owning process.
🏷️ `#network` `#hosts`
### `lsof -t -i :8080` — just the PID (the kill pipeline)
```bash
lsof -t -i :8080              # one bare PID per line — nothing else (verified byte-for-byte)
kill $(lsof -t -i :8080)      # the classic "free my port" one-liner
```
`-t` is terse mode: no header, no columns, only PIDs — built to be piped into `kill`, `xargs` or a shell loop. It also implies `-w` (warnings off), because output meant for programs must stay clean.
🏷️ `#network` `#scripting` `#must-know`

---

## 🧩 Selection logic & scripting — where lsof surprises everyone

### The default is OR — selections widen, they do not narrow
```bash
lsof -p 1 -i :8080    # verified live: the result is the UNION — PID 1's files PLUS the port holder
```
This is the single most misunderstood thing about lsof. Without `-a`, every selection you add *adds* results: `-p` matches some files, `-i` matches others, and you get both sets. Intuition says "the sockets of PID 1"; lsof hears "PID 1's files, and also that port". The next entry is the fix.
🏷️ `#logic` `#gotcha` `#must-know`
### `lsof -a` — AND: selections must all match
```bash
lsof -a -p 17270 -i    # only 17270's NETWORK files (verified: its regular files disappear)
```
`-a` ANDs every other selection together: a file is listed only if it satisfies all of them. The manual's own caution is worth obeying — put `-a` first, because it applies to the whole selection list wherever it stands, and reading the command left-to-right as if it were positional has burned many people.
🏷️ `#logic` `#gotcha` `#must-know`
### `^` exclusions are pre-filters — neither ORed nor ANDed
```bash
lsof -u ^root -i :8080    # verified EMPTY (exit 1) — although the -i half alone matches a root process
```
Negations (`-u ^x`, `-p ^x`, `-g ^x`, `-c ^x`, negated states) are applied *first*, before any OR or AND arithmetic: first throw away everything root owns, *then* evaluate the rest. So an exclusion can silently empty a result that "should" match — when an lsof query returns nothing, check whether a `^` somewhere ate your target.
🏷️ `#logic` `#gotcha`
### `lsof -g PGID` — a whole process group at once
```bash
lsof -g 17270    # every process in the group — verified against a session leader (pgid = its pid)
```
When a supervisor spawns a tree of helpers, the group is the unit you actually care about. Note the man page's fine print: bare `-g` with no value lists process group IDs in the output's PGID column instead of selecting — the value is what makes it a selection.
🏷️ `#logic` `#process`
### `lsof -d cwd` — select by file-descriptor class
```bash
lsof -a -p 17270 -d cwd     # verified: only the working-directory row survives
lsof -a -p 17270 -d txt     # verified: only the program-text rows survive
lsof -d 0-2                 # numeric FDs and ranges work too
```
`-d` selects on the FD column: names (`cwd`, `rtd`, `txt`, `mem`, `mmap`), numbers, and ranges. The list obeys its own rule — prefix *every* value with `^` to make it an exclusion list, or none; mixing the two is rejected.
🏷️ `#logic` `#files`
### `lsof -Fpcn` — field output, the parser's format
```bash
lsof -Fpcn -i :8080    # verified output: one field per line — p<PID>, c<command>, n<name>
lsof -F0pcn -i :8080   # the 0: fields end with a NUL byte instead of a newline (records keep \n)
```
`-F` prints selected fields as letter-prefixed lines (`p` PID, `c` command, `f` fd, `n` name…), the format meant to be read by awk or Python rather than by eyes. Two traps, both verified: the letters must be *attached* to `-F` — write `-F pcn` with spaces and lsof treats `pcn` as a file name to look up; and with `-F0` the NUL terminates each *field* while records are still newline-separated, which is exactly the split a robust parser wants.
🏷️ `#scripting` `#output`
### `lsof -r 2` and `lsof +r 2` — repeat mode, endless or self-ending
```bash
lsof -r 2 -i :8080    # re-list every 2 seconds, FOREVER — ======= lines separate the cycles
lsof +r 2 -i :8080    # same, but exits by itself at the first cycle that lists nothing
```
Verified against a listener that died after 3 seconds: the `+r` run printed three cycles and exited on its own with status 0 (it exits 1 only if *no* cycle ever listed a file). Details that matter: the separator is exactly seven equals signs, `=======`; it is printed even in `-t` mode, so a PID pipeline fed by `-r` must filter it out; and `-r` without `+` never ends — in a script, that is a hang, not a watch.
🏷️ `#scripting` `#monitoring` `#gotcha`

---

## 🔧 Output, privileges & exit codes

### `lsof -o` and `lsof -s` — force what the SIZE/OFF column means
```bash
lsof /var/log/app.log         # default: the column shows size OR offset, whichever lsof has
lsof -o /var/log/app.log      # force OFFSET — header becomes OFFSET, an unread file shows 0t0 (verified)
lsof -s -- /var/log/app.log   # force SIZE — header becomes SIZE (verified: the fixture's 12345)
```
The SIZE/OFF column switches meaning per file, which is fine for eyes and bad for comparisons. `-o` pins it to the file offset, `-s` pins it to the size; the two are mutually exclusive. And `-s` hides a verified trap: it can take a `protocol:state` value, so in `lsof -s /path` the path is *swallowed as that value* and the command errors out — a file operand after `-s` needs the `--` guard shown above.
🏷️ `#output` `#gotcha`
### `lsof -b` — never block on the kernel
```bash
lsof -b    # avoids lstat/readlink/stat calls that can hang — the dead-NFS-server rescue mode
```
Some of the kernel calls lsof makes while gathering data can block indefinitely — classically, stat-ing files on an NFS mount whose server has died, which makes plain `lsof` hang exactly when you need it most. `-b` skips those calls (the manual warns some output fields may then be less complete). Verified on the fixture: same rows, no hang.
🏷️ `#output` `#nfs` `#rescue`
### Exit codes — 0, 1, and the `-Q` silencer
```bash
lsof -i :8080 >/dev/null; echo $?    # 0 — something was listed
lsof -i :59999 >/dev/null; echo $?   # 1 — nothing matched (empty stdout). A bad option also exits 1.
lsof -Q -i :59999; echo $?           # 0 — -Q ignores failed search terms (all verified)
```
The contract: exit 0 means "at least one file was listed"; exit 1 means "nothing matched" *or* an error occurred (errors explain themselves on stderr). `-Q` tells lsof not to treat an empty search term as a failure. Remember the `+D` special case from the basics: a directory tree full of unopened files is a pile of failed search terms, so `+D` exits 1 even while printing matches — judge `+D` by its output, or add `-Q`.
🏷️ `#exit-codes` `#scripting` `#gotcha` `#must-know`
### Permissions — root sees all; you see yours, and shadows of others'
```bash
sudo lsof    # the full picture needs root
```
Verified by running the same queries as user `nobody` against a root-owned process: its open files collapse to a `NOFD` row — `/proc/<pid>/fd (opendir: Permission denied)` — and entries like cwd/txt print as `unknown` with `(readlink: Permission denied)`. And when lsof cannot even stat some mounted filesystem, it warns on stderr: `can't stat() … Output information may be incomplete.` — meaning the listing you got is silently partial. Two habits follow: reach for `sudo` before concluding "nothing has it open", and never ignore that warning.
🏷️ `#permissions` `#gotcha` `#must-know`
### `lsof -w` — silence the warnings
```bash
lsof -w    # verified: the "can't stat()" / "Output information may be incomplete" warnings vanish
```
`-w` suppresses warning messages (the inverse, `+w`, re-enables them where a default turned them off — `-t` implies `-w`, for instance). Reach for it in scripts and cron jobs where stderr noise pages a human — but remember what you are silencing: a suppressed "information may be incomplete" is still incomplete information.
🏷️ `#output` `#scripting`

---

## 🧭 lsof vs ss vs fuser — the honest division of labor

| The job | Reach for |
|---|---|
| Which process holds this port, with its files and user | `lsof -i :8080` — one listing has PID, command, user, FD |
| A fast socket table on a very busy host | `ss` — it reads netlink directly instead of walking processes |
| Kill everything using a file or mount, in one shot | `fuser -k /path` — fuser signals processes itself; lsof only reports |
| Deleted-but-open files, FD modes, offsets, per-process everything | `lsof` — the others do not model open files at all |
| Socket states and TCP internals (timers, congestion) | `ss -ti` — deeper socket detail than lsof prints |

lsof's territory is the *file* view of the world — every socket is a file, every file has an owner. ss is the faster, deeper *socket* tool; fuser is the blunt instrument that acts instead of reporting.

---

## ⚠️ Implementation notes

- Verified on **lsof 4.95.0 (Linux)** against the live fixture described at the top; the man page (Lsof.8) was the semantic reference wherever the binary was ambiguous.
- The `+D` exit-status behavior and the `-s` argument trap in this sheet are not documentation quotes — both were reproduced locally, twice each, before being written down.
- macOS ships its own lsof lineage: the core selection flags (`-i`, `-p`, `-u`, `-a`, `+L1`, `-t`) exist there too, but the permission/`NOFD` behavior and the `+D` exit-status quirk above were verified on Linux only — check the local man page before scripting against them on a Mac.
- When a result looks wrong, suspect the logic before the tool: OR-by-default, `^` pre-filters and `-F`'s attached letters account for nearly every "lsof is lying" report.

## Contributing

Found an error, or a case worth adding? Open an issue or a PR. Before submitting a command, please actually run it and note your `lsof -v` version — this sheet only prints what has been executed.

## License

MIT © 2026 Guangyi Zhao
