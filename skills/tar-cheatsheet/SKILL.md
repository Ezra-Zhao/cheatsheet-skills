---
name: tar-cheatsheet
description: 'Use when the user needs tar commands: creating and listing archives (-c, -t, -d diff), the compression flags (gzip -z, bzip2 -j, xz -J, zstd via the external zstd program) and why a compressed archive cannot be appended to, updated or deleted from, controlled extraction (one member by its exact stored name, -C target directory, --strip-components, member to stdout with -O, overwrite/refuse/skip behavior, absolute paths defused on extraction), selection rules (--exclude anchoring: no slash matches the basename at any depth, a slash anchors at the start of the member name, -T and -X list files, --newer-mtime, and the fact that tar does not glob on create so the shell does it instead), append and update (-r, -u, -A catenate, --delete, plain archives only), --listed-incremental backups and the restore catch (in order, and keep the -g snapshot file or deleted files come back), permissions and ownership on the way out (umask by default, -p preserves modes, root restores original owners while everyone else owns what they extract), sparse files (--sparse) and symlinks/hardlinks stored as links (-h dereferences), streaming with -f - over pipes and ssh, splitting archives for transport, verification without a built-in checksum, and the exit-code contract (0 success, 1 recoverable differences or file-changed-while-reading, 2 fatal errors).'
---

# tar Cheatsheet — Archives That Behave the Way You Think, Proven Live

One page. Thirty entries: creating and reading archives, the compression flags, extraction with real control (single members, `-C`, `--strip-components`, tar's own wildcards), the selection rules (`--exclude` anchoring, file lists, the glob tar refuses to do), append/update/incremental backups and their hard limits, permissions and ownership on the way out, sparse files and links, streaming over pipes and ssh, and the exit-code contract that tells you whether any of it actually worked. No folklore: every entry was **run for real** against a fixture tree — nested directories, symlinks and hardlinks, a 64 MiB sparse file, files owned by another user, setuid and world-writable modes — with GNU tar 1.35, plus a 1.2 GiB file that kept growing while tar read it. Where this build surprised us (it did, repeatedly), the sheet says so.

> 🌍 Read this project in your language: [中文](README.md) · [Español](README.es.md) · [Português](README.pt.md)

Docs: https://www.gnu.org/software/tar/manual/

---

## 🧱 Create & inspect

### `tar -cvf archive.tar dir/` — create a plain archive
```bash
tar -cvf archive.tar project/    # c = create, v = verbose (names as stored), f = file
```
Member names are stored exactly as you spell the operands: `project/` stores `project/`, `project/a.txt`, … — the spelling you choose here is the spelling every later extraction must match (two entries below live off that fact). Plain tar is just a container: no compression, files laid end to end with 512-byte headers.
🏷️ `#basics` `#must-know`
### `tar -czvf archive.tar.gz dir/` — gzip, the default choice
```bash
tar -czvf archive.tar.gz project/    # z = gzip; extract later with -xzvf, list with -tzvf
```
The `z` pipes the archive through gzip on the way out (and back in on `-x`/`-t`). Two consequences worth knowing now: a compressed archive is a *stream* — you cannot append to it, update it, or delete from it later (the append section proves this); and a listing that stops early is how corruption first shows up (the verification entry uses exactly that).
🏷️ `#basics` `#compression` `#must-know`
### `tar -cjf` / `tar -cJf` / `tar --zstd` — bzip2, xz, zstd
```bash
tar -cjvf archive.tar.bz2 project/   # j = bzip2: smaller than gzip, slower
tar -cJvf archive.tar.xz project/    # J = xz: smallest of the three classics, slowest
tar --zstd -cvf archive.tar.zst project/   # zstd: fast — but shells out to the zstd program
```
All three were round-tripped live here except zstd — instructively: `--zstd` is not built into tar, it runs the external `zstd` command, and on a machine without it the create dies with `zstd: not found` / `tar: Child returned status 127` (verified on this box). `j` and `J` behave the same way in principle (external compressors), they just happen to be installed almost everywhere. Rule: the letter is a promise that a program exists on *both* ends.
🏷️ `#compression`
### `tar -tf` vs `tar -tvf` — names only, or the full listing
```bash
tar -tf archive.tar        # member names, one per line — the scriptable form
tar -tvf archive.tar       # like ls -l: mode, owner, size, date, name per member
```
Verified side by side: `-tf` prints names and nothing else; adding `v` prints the mode string, owner and a timestamp per member — the listing that tells you a symlink is a symlink (`l` in the first column) and a hardlink carries size 0 (`h`), before you extract anything.
🏷️ `#inspect` `#must-know`
### Find a member without extracting — list, then grep
```bash
tar -tf archive.tar | grep 'sub/notes.txt'    # is it in there, and under what exact name?
```
tar has no "search" mode; the list *is* the search. This is the step that saves you from the two classic extraction failures below: the name in the archive is `./notes.txt` or `project/sub/notes.txt`, not the `notes.txt` you were about to ask for. Get the stored spelling from the listing, then extract with it verbatim.
🏷️ `#inspect` `#scripting`
### `tar -df archive.tar` — compare the archive against the filesystem
```bash
tar -df archive.tar          # a.k.a. --diff / --compare; run from where the members resolve
echo $?                      # 0 = identical, 1 = something differs (verified both ways)
```
tar walks the archive and compares each member with the file on disk — content and metadata. Verified: untouched tree → exit 0, silence; append one line to one file → exit 1 and the file is named. This is the closest thing tar has to a verify command for *content* (as opposed to mere readability), and the exit code is the scriptable part.
🏷️ `#inspect` `#verify`

---

## 📦 Extract with control

### Absolute paths are defused on the way in
```bash
tar -cvf abs.tar /home/you/project/hello.txt
# tar: Removing leading `/' from member names     (verified warning)
tar -tf abs.tar   # -> home/you/project/hello.txt — stored RELATIVE
```
You cannot accidentally create an archive that extracts back onto absolute paths: tar strips the leading `/` at create time, warns you, and stores the relative name. (The `-P` flag overrides this. Almost nothing you do wants `-P`: an archive that writes to absolute paths on extraction is a loaded weapon, and tar makes you load it deliberately.)
🏷️ `#extract` `#gotcha` `#must-know`
### Extract one member — the name must match *exactly*
```bash
tar -xvf archive.tar project/sub/notes.txt   # the stored name, verbatim
tar -xvf archive.tar notes.txt               # tar: notes.txt: Not found in archive (exit 2)
```
Verified trap, the single most common tar failure: an archive made with `tar -cf dot.tar -C dir .` stores `./hello.txt`, `./sub/notes.txt` — and asking for `hello.txt` fails with exit 2 even though the file is right there. The fix is either the exact stored name (`./hello.txt`) or the wildcard form two entries down (`--wildcards '*hello.txt'`, verified). When in doubt, list first (entry 5).
🏷️ `#extract` `#gotcha` `#must-know`
### `tar -xf archive.tar -C dir` — extract somewhere else
```bash
mkdir -p /tmp/restore && tar -xf archive.tar -C /tmp/restore
```
`-C` changes directory before extracting (and can appear several times in one command, between member groups). Verified limit: the target must already exist — `-C` to a missing directory is `tar: /nope: Cannot open: No such file or directory`, exit 2. tar creates the member paths *inside* the target, never the target itself; the `mkdir -p` is yours to write.
🏷️ `#extract`
### `--strip-components=N` — peel leading directories off
```bash
tar -xf deep.tar --strip-components=2    # src/sub/deep/data.bin lands as deep/data.bin
```
Created from `src/sub/deep/data.bin`, extracted with `--strip-components=2`: the first two components (`src/sub`) are dropped and the file lands at `deep/data.bin` (verified, with nothing created above it). The standard move for archives that wrap everything in one top folder you don't want. Members with fewer components than N are skipped silently — count carefully.
🏷️ `#extract`
### `--wildcards` — tar's own glob, and its `*` crosses `/`
```bash
tar -xf tree.tar --wildcards 'sub/*.txt'                        # matches sub/deep/deep.txt TOO (verified)
tar -xf tree.tar --wildcards --no-wildcards-match-slash 'sub/*.txt'   # only sub/notes.txt (verified)
```
Two verified differences from shell globbing. First, extraction patterns are literal member names until you say `--wildcards` — without it, `sub/*.txt` is looked up as a file literally named `sub/*.txt` and not found. Second, with wildcards on, `*` matches `/` as well by default, so `sub/*.txt` reaches into `sub/deep/`; `--no-wildcards-match-slash` restores the shell-like one-level behavior. Quote the pattern — you want tar globbing it, not your shell (see the create-side trap in the selection section).
🏷️ `#extract` `#wildcards` `#gotcha`
### Overwriting: the default, the refusal, and the quiet skip
```bash
tar -xf archive.tar                        # default: silently overwrites existing files (verified)
tar -xf archive.tar --keep-old-files       # -k: refuses — "File exists", exit 2, your edit survives (verified)
tar -xf archive.tar --skip-old-files       # keeps existing files, exit 0, says nothing (verified)
```
All three were run against a locally edited file. The default clobbers without a word — fine for restores, dangerous for "just peek at one file" extractions into a live tree. `-k` turns each collision into an error (and the run into exit 2); `--skip-old-files` is the polite middle: extract what's missing, leave what exists, succeed.
🏷️ `#extract` `#safety`
### `tar -xOf archive.tar member` — a member straight to stdout
```bash
tar -xOf archive.tar project/notes.txt              # -O: content to stdout, nothing hits the disk
tar -xOf archive.tar project/data.bin | sha256sum   # hash a member without extracting it
```
Verified byte-for-byte against the source file. Members come out in archive order when you name several. This is the read-only inspection tool: preview a config, hash a payload, pipe a member into another program — the filesystem is never touched.
🏷️ `#extract` `#scripting`

---

## 🎯 Selection — what goes in

### `--exclude='*.tmp'` — no slash: matches the basename, at any depth
```bash
tar -cf backup.tar --exclude='*.tmp' project/
```
Verified against a tree with `top.tmp`, `sub/inner.tmp` and `sub/deep/x.tmp`: all three vanished from the archive, everything else stayed. A pattern without a slash is compared against each member's *basename*, so it applies at every level of the tree. This is the form you want for junk extensions — `*.tmp`, `*.log`, `*~`.
🏷️ `#selection` `#exclude` `#must-know`
### `--exclude='src/*.tmp'` — with a slash: anchored at the start of the name
```bash
tar -cf backup.tar --exclude='src/sub/*.log' src/   # src/app.log SURVIVES; src/sub/debug.log is dropped (verified)
```
A pattern containing a slash is matched against the member name from its first character — anchored, not floating. And the anchoring has a sting, also verified: the `*` in a slash pattern still crosses `/`, so `--exclude='src/*.tmp'` removed the deep `.tmp` files under `src/` as well. Anchored start, unanchored depth — hold both halves in your head at once.
🏷️ `#selection` `#exclude` `#gotcha`
### `-T list.txt` and `-X patterns.txt` — member and exclude lists from files
```bash
tar -cf partial.tar -T list.txt      # archive exactly the names in list.txt, one per line (verified)
tar -cf backup.tar -X xlist.txt src/ # drop every name matching a pattern line in xlist.txt (verified)
```
`-T` (a.k.a. `--files-from`) replaces the operand list with the file's lines — the build is exactly those members, no more (verified). `-X` is `--exclude` read from a file, one pattern per line, same anchoring rules as the two entries above. These are how backup scripts keep their policy in version control instead of in a command line nobody can read.
🏷️ `#selection` `#scripting`
### `--newer-mtime='2024-01-01'` — only files changed after a date
```bash
tar -cf delta.tar --newer-mtime='2024-01-01' project/
```
Verified with one file backdated to 2020 and one current: the archive held the current file only. `--newer-mtime` compares modification times (its sibling `--newer` compares mtime *or* ctime, whichever is newer — a metadata touch then counts). Useful for hand-rolled delta backups; for real incremental chains, the snapshot machinery in the next section is the honest tool.
🏷️ `#selection` `#backup`
### tar does not glob on create — your shell does, badly
```bash
cd src && tar -cf a.tar *.txt     # the SHELL expands: only top-level .txt files are archived (verified)
cd src && tar -cf a.tar '*.txt'   # tar gets the literal name: "Cannot stat", exit 2 (verified)
```
Both forms surprise. Unquoted, the shell expands `*.txt` before tar runs — files in subdirectories are silently *not* in the archive, because the shell's `*` doesn't descend. Quoted, tar receives `*.txt` as a filename and refuses: unlike extraction (with `--wildcards`), create-side operands are never globbed by tar. If you want a tree, name the directory; if you want a pattern, build the list with `find … -print0` and `-T - --null`.
🏷️ `#selection` `#gotcha` `#must-know`

---

## 🔁 Append, update, incremental

### `tar -rf archive.tar file` — append (plain archives only)
```bash
tar -rf archive.tar project/hello.txt   # appends ANOTHER copy; the archive now holds the name twice (verified)
tar -xf archive.tar                     # both copies are written in order — the LAST one wins on disk (verified)
```
Append does not replace: it adds a second member with the same name, and extraction replays the archive front to back, so the later copy is what remains. That is the whole mechanism — and its hard limit, verified: on a compressed archive `-r` dies with `tar: Cannot update compressed archives`, exit 2. Appending is a plain-tar-only operation, because a compressed stream has no "end of the last member" you can seek to.
🏷️ `#append` `#gotcha` `#must-know`
### `tar -uf archive.tar dir/` — update: append only what's newer
```bash
tar -uf archive.tar project/   # files whose mtime is newer than their archived copy get appended
```
Verified both halves: with nothing changed, `-u` is a true no-op (exit 0, archive byte-size unchanged); after touching one file, exactly that file is appended (as a second copy — the last-wins rule above applies). Same compressed-archive ban as `-r`. `-u` is a poor man's incremental for a single directory; the real thing is next.
🏷️ `#append` `#backup`
### `--listed-incremental` — real incremental backups, with a restore catch
```bash
tar -cf level0.tar -g snapshot.snar project/   # level 0: everything; snapshot.snar records the state
tar -cf level1.tar -g snapshot.snar project/   # level 1: only what changed since (verified: 1 of 2 files)
# restore — IN ORDER, and keep the -g:
tar -xf level0.tar -g restore.snar -C /restore && tar -xf level1.tar -g restore.snar -C /restore
```
The snapshot file is the memory of the chain. Verified end to end: level 0 held both test files, level 1 only the modified one — and here is the catch that bites in real restores: a file *deleted* between levels is removed on restore **only if you extract with `-g`** (verified: with `-g`, the deleted file is gone; without it, the plain restore quietly resurrects it). Incremental archives restored without their snapshot semantics are not the backup you think you have.
🏷️ `#backup` `#incremental` `#gotcha` `#must-know`
### `tar -Af a.tar b.tar` and `--delete` — catenate and in-place delete
```bash
tar -Af a.tar b.tar                          # append b.tar's members onto a.tar (verified)
tar --delete -f a.tar project/old.txt        # rewrite a.tar without that member (verified)
```
`-A` glues two plain archives together (members keep their names; duplicates follow the last-wins rule). `--delete` is the only in-place edit tar offers: it streams the archive through and writes back a copy minus the named members — slow on big archives, and like `-r`/`-u`, plain archives only. On anything compressed, all three refuse; decompress first or rebuild.
🏷️ `#append` `#edit`

---

## 🔐 Permissions, ownership & special files

### Extraction permissions: umask rules — until `-p` says otherwise
```bash
tar -xf archive.tar        # as a normal user: stored modes are trimmed by your umask (verified)
tar -xpf archive.tar       # p = --preserve-permissions: stored modes land exactly
```
Verified as an unprivileged user with umask 022: a file stored as 777 extracted as 755, and a setuid script stored as 4755 came out as plain 755 — the setuid bit is stripped for non-root extractors no matter what. With `-p`, the 777 survived intact. Root plays by different rules (the next entry): for root, preservation is the default posture. Know which user your restore runs as before you promise anyone their modes back.
🏷️ `#permissions` `#extract` `#gotcha`
### Ownership: root restores owners; everyone else owns what they extract
```bash
tar -xf archive.tar                    # as root: files get their ARCHIVED owner back (verified: uid 65534 restored)
tar -xf archive.tar --no-same-owner    # as root: files belong to root instead (verified)
```
Verified with a member owned by `nobody`: extracted as root, it came back owned by `nobody` — root extraction defaults to `--same-owner`. A non-root user can never do this (no privilege to chown), so their files always belong to them; `--no-same-owner` is how root opts into the same behavior. Add `--numeric-owner` when the *names* on the restoring machine don't mean what they meant on the source — tar otherwise maps uid→name→uid through the local passwd file.
🏷️ `#permissions` `#ownership`
### `--sparse` — don't archive the holes byte by byte
```bash
tar --sparse -cf sparse.tar disk.img   # a 64 MiB all-holes file: archive under 1 MiB (verified)
tar -cf plain.tar disk.img             # same file without --sparse: archive over 60 MiB (verified)
```
Verified with a 64 MiB truncated (fully sparse) file: the plain archive was essentially the file's full size; with `--sparse` it shrank below 1 MiB, and extraction recreated a file whose apparent size is 64 MiB while its disk use stays near zero. VM images, database files and log files with preallocated space are where this matters. Without the flag nothing breaks — you just ship zeros at full price.
🏷️ `#sparse` `#compression`
### Symlinks and hardlinks are stored as links — `-h` stores content instead
```bash
tar -tvf links.tar   # symlink member: "l … link.txt -> hello.txt"; hardlink: "h … hard2.txt", size 0 (verified)
tar -chf deref.tar project/   # h = --dereference: every link becomes a regular file with the content (verified)
```
By default tar preserves the link structure: a symlink is archived as a symlink, and the second name of a hardlinked file is archived as a link to the first (extracting restores the shared inode — verified). `-h` flips it: the archiver follows links and stores the *content* under each name. Dereferenced archives are bigger but self-contained — the right choice when the link targets live outside the tree you're archiving.
🏷️ `#links` `#must-know`

---

## 🌐 Pipes, remote, split & verify

### Streaming: `-f -` is the archive, ssh is just a pipe
```bash
tar -cf - project/ | tar -xf - -C /restore              # local pipe form (verified end to end)
ssh host 'tar -cf - project/' | tar -xf - -C /restore   # same bytes, the network is the pipe
ssh host 'tar -xf - -C /restore' < archive.tar          # push an archive the other way
```
`-f -` makes the archive stdin/stdout, and once it's a stream, any transport works — the ssh forms are the local pipe with a network in the middle (the pipe form is what was verified here; there is no sshd on this box to test the ssh hop itself, and the tar side of both commands is identical). Add `z` on both ends to compress in flight. This is also how you archive to a machine with no shared storage and no temp space for a file.
🏷️ `#remote` `#scripting` `#must-know`
### Split an archive for transport, reassemble with `cat`
```bash
tar -czf - project/ | split -b 200M - part.     # part.aa, part.ab, … (verified with small parts)
cat part.* | tar -tzf -                          # glob order = byte order; verify before extracting
```
Verified: a gzipped stream chopped into 200-byte parts reassembled through `cat part.*` listed perfectly. Two disciplines: the parts must be fed back in lexicographic order — the shell glob does this, a hand-typed list might not — and you verify the reassembled stream (`-t`) before you trust it, because a missing middle part is exactly the truncation failure in the next entry.
🏷️ `#remote` `#split`
### Verification: tar has no checksum — here is the honest substitute
```bash
tar -tzf archive.tar.gz >/dev/null; echo $?   # 0 = the whole stream parsed (verified on intact archive)
sha256sum archive.tar.gz > archive.tar.gz.sha256   # integrity of the FILE, from outside tar
```
tar stores no per-file checksums you can audit later (the header checksum only guards header corruption), so verification is layered: a full listing that reaches the end proves the stream is *readable*; `sha256sum` proves the file is *unchanged since you hashed it*; `--diff` (entry 6) proves content against a live tree. And one verified limit on the listing test: a plain archive cut short **inside its trailing zero-block padding still exits 0**, with only a `tar: A lone zero block` warning — a mid-member cut is what produces the exit-2 `Unexpected EOF in archive`. Exit 0 means "everything present parsed", not "nothing is missing".
🏷️ `#verify` `#gotcha` `#must-know`
### Exit codes & failure modes — the contract
```bash
echo $?   # 0 = success · 1 = "differs / changed while reading" · 2 = fatal
```
Verified one by one on this machine:

| Code | Verified case | What tar said |
|---|---|---|
| 0 | create / list / extract / `--diff` on an untouched tree | — |
| 1 | `--diff` after a file was modified | the differing member is named |
| 1 | archiving a 1.2 GiB file that kept growing during the read | `tar: big.bin: file changed as we read it` |
| 2 | asking for a member that isn't in the archive | `tar: name: Not found in archive` |
| 2 | `-r` / `-u` / `--delete` on a compressed archive | `tar: Cannot update compressed archives` |
| 2 | archive cut short mid-member | `tar: Unexpected EOF in archive` |
| 2 | `-C` to a directory that doesn't exist | `tar: dir: Cannot open: No such file or directory` |

The operational reading: 1 is a *warning with content* — the archive was made, but something in it is stale or different, which for a live backup is a decision, not a disaster. 2 means the operation did not happen. Scripts that only test "non-zero = failed" will treat a good backup of a busy filesystem as a failure every night; scripts that ignore stderr will miss the 1s that matter.
🏷️ `#exit-codes` `#scripting` `#must-know`

---

## ⚠️ Implementation notes

- Verified on **GNU tar 1.35 (Linux)** against the fixture described at the top; assertion script and full results are kept with the project's records (63 assertions, all passing).
- BSD tar (macOS) and busybox tar share most flags used here, but the wildcard-slash behavior, `--listed-incremental` snapshot format and the exact exit-code wording above are GNU tar behavior as tested — check before scripting against them elsewhere.
- The two behaviors most likely to bite in production are both restore-side: incremental archives restored without `-g` resurrect deleted files, and a listing that exits 0 does not prove the tail of a plain archive survived — the padding is zeros, and zeros are patient.
- Compression flags shell out to external programs (`gzip`, `bzip2`, `xz`, `zstd`); an archive format is only portable to machines that have the program.

## Contributing

Found an error, or a case worth adding? Open an issue or a PR. Before submitting a command, please actually run it and note your `tar --version` — this sheet only prints what has been executed.

## License

MIT © 2026 Guangyi Zhao
