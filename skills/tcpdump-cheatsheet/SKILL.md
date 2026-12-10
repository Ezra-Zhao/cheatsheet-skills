---
name: tcpdump-cheatsheet
description: 'Use when the user needs tcpdump commands: listing interfaces (-D), live capture on one interface or all interfaces (-i, -i any) and its permission requirements, stopping name and port-name resolution (-n, -nn), host and network filters (host, src/dst host, net CIDR — all of which also match ARP), port filters (port, src/dst port, portrange), protocol filters (tcp, udp, icmp, arp, and vlan — including the verified fact that a bare tcp/udp primitive does not match inside an 802.1Q tag and the filter must start with "vlan and tcp"), combining filters with and/or/not, parentheses and ether host MAC filters, capture files (-w write raw pcap, -r read back with any filter, -c packet count), rotation by size (-C in whole millions of bytes with -W ring count) and by time (-G with strftime filenames), and output control (-v/-vv/-vvv verbosity, -X hex+ASCII dump, -A ASCII payload including the IP/TCP header garbage lines, -e link-layer headers, -tttt timestamps, -s snaplen truncation, -l line buffering for pipes).'
---

# tcpdump Cheatsheet — Capture Filters That Match What You Meant, Proven on a Real Pcap

One page. Thirty entries: picking an interface, the two flags that stop name lookups from lying to you, host/port/network filters, protocol filters (including the VLAN trap), combining filters with real logic, writing and reading capture files, rotating them, and reading the output at the depth you actually need. No folklore: every filter and output flag below was **run for real** — tcpdump 4.99.4 reading a deterministic 12-packet fixture (ICMP, TCP with an HTTP payload, DNS over UDP, ARP, NTP, and one 802.1Q VLAN-tagged packet), 44 assertions in all. Live capture itself could not be run in our sandbox (the kernel refused with `Operation not permitted` — no CAP_NET_RAW), so the three live-capture entries are syntax-checked against `tcpdump -h` and the man page, and the sheet says so where it matters. Where this build surprised us (bare `tcp` does *not* see inside a VLAN tag), the sheet says that too.

> 🌍 Read this project in your language: [中文](README.md) · [Español](README.es.md) · [Português](README.pt.md)

Docs: https://www.tcpdump.org/manpages/tcpdump.1.html

---

## 🚀 Getting started

### `tcpdump -D` — list the interfaces you can capture on
```bash
tcpdump -D          # 1.eth0  2.any  3.lo  … (numbered; use the name or the number)
```
Always the first command on a new box: the interface names are what every `-i` below consumes, and `any` (capture on all interfaces at once) and `lo` (loopback) show up here too. In our sandbox even this was refused (`Can't open netlink socket: Operation not permitted`) — that error means the *environment* lacks capture permission, not that the interface is missing; on a normal host it prints the list.
🏷️ `#basics` `#must-know`
### `tcpdump -i eth0` — capture live traffic on one interface
```bash
sudo tcpdump -i eth0            # Ctrl-C to stop; summary counts print on exit
sudo tcpdump -i eth0 -c 20      # …or stop by itself after 20 packets
```
Capture needs root or CAP_NET_RAW — in our sandbox the attempt was refused with `You don't have permission to perform this capture on that device (socket: Operation not permitted)`, which is exactly the error to recognize on locked-down machines. Everything else in this sheet (filters, files, output) behaves identically on live traffic and on a saved file, and the file side is what we verified packet by packet.
🏷️ `#basics` `#capture` `#must-know`
### `tcpdump -i any` — capture on every interface at once
```bash
sudo tcpdump -i any -n 'port 53'    # which interface did the DNS query leave on? Now you know
```
`any` is a pseudo-interface: packets from all interfaces in one stream. Two honest costs: you lose the per-interface direction markers you'd get capturing one interface at a time (add `-e` and read the link headers), and on Linux `any` delivers cooked (SLL) frames, not raw Ethernet — MAC filters from the logic section do not apply there. Use it to *find* the interface, then re-capture on the real one.
🏷️ `#capture`
### `tcpdump -n` — stop resolving hostnames
```bash
tcpdump -n -r capture.pcap      # 192.168.1.10.51000, not some-reverse-name.example
```
Verified side by side on the fixture: without `-n`, tcpdump reverse-resolves addresses and service names (port 80 printed as `http`); with `-n`, addresses print as raw IP numbers — but port names are still resolved (port 80 keeps printing as `.http` until you add the second `n`, next entry). Resolution is not just slow — on a busy capture it *generates DNS traffic of its own* and can print names that were true when the resolver answered, not when the packet flew. Default to `-n` unless a name is the thing you're hunting.
🏷️ `#basics` `#output` `#must-know`
### `tcpdump -nn` — stop resolving port names too
```bash
tcpdump -nn -r capture.pcap     # .80 and .53 — never .http and .domain
```
The second `n` extends the ban to port→service-name mapping. Verified: with `-n` alone, port 80 still printed as `.http`; with `-nn` every port stayed numeric. Scripts that grep captures should always use `-nn` — `grep ':80 '` cannot match a line tcpdump decided to spell `.http`.
🏷️ `#output` `#scripting`

---

## 🎯 Host & port filters

### `host 192.168.1.1` — traffic to or from one host
```bash
tcpdump -n -r capture.pcap 'host 192.168.1.1'     # 3 of our 12 fixture packets
```
`host` matches either direction. And one verified subtlety: it matches **ARP too** — our count of 3 is the ICMP request, the reply, *and* the ARP who-has for that address. If you only want IP traffic, say `ip host …` and the ARP packet drops out.
🏷️ `#filter` `#must-know`
### `src host` / `dst host` — pin the direction
```bash
tcpdump -n -r capture.pcap 'src host 192.168.1.10'   # 7 packets
tcpdump -n -r capture.pcap 'dst host 192.168.1.10'   # 3 packets
```
Same fixture, same host, very different answers — direction is half the meaning of a filter. Replies are the classic miss: filtering only `src host <server>` hides every request that server ever answered.
🏷️ `#filter`
### `net 192.168.1.0/24` — a whole subnet, CIDR form
```bash
tcpdump -n -r capture.pcap 'net 192.168.1.0/24'    # 10 of 12 packets (ARP included, as with host)
```
Matches when *either* endpoint is inside the network. The older `net 192.168.1 mask 255.255.255.0` spelling is equivalent; CIDR is what everyone writes now. Combine with `src net` / `dst net` when direction matters.
🏷️ `#filter`
### `port 53` — one port, either direction, TCP or UDP
```bash
tcpdump -n -r capture.pcap 'port 53'    # exactly the DNS query + response: 2 packets
```
`port` is protocol-agnostic: it matches TCP and UDP alike. That is usually what you want for DNS (which lives on both) and a surprise for everything else — narrow it with the protocol primitives in the next section when it isn't.
🏷️ `#filter` `#must-know`
### `src port` / `dst port` — direction for ports
```bash
tcpdump -n -r capture.pcap 'src port 51000'   # the two packets our client sent from 51000
tcpdump -n -r capture.pcap 'dst port 80'      # SYN + the HTTP request itself: 2 packets
```
Server-side debugging lives on `dst port` (requests arriving) versus `src port` (replies leaving). Note the reply to a web request has `src port 80` — the two filters partition the conversation, neither contains it.
🏷️ `#filter`
### `portrange 8000-9000` — a span of ports
```bash
tcpdump -n -r capture.pcap 'portrange 8000-9000'   # catches the lone packet to 8080
```
The working form for dev servers, ephemeral ranges and "something in the 8000s". Accepts the same `src`/`dst` qualifiers as `port`.
🏷️ `#filter`

---

## 🔬 Protocol filters

### `tcp` — TCP only (and the VLAN asterisk)
```bash
tcpdump -n -r capture.pcap 'tcp'    # 5 of 12 — not 6. See the vlan entry for the missing one
```
Matches IPv4 and IPv6 TCP. Verified count on the fixture is 5, although the fixture holds 6 TCP packets: the sixth rides inside an 802.1Q VLAN tag, and a bare `tcp` primitive does not look inside the tag. That gap is a feature of the filter language, not a bug — but you have to know it's there.
🏷️ `#filter` `#protocol` `#must-know`
### `udp` — UDP only
```bash
tcpdump -n -r capture.pcap 'udp'    # 3 packets: DNS query, DNS response, NTP
```
DNS, NTP, DHCP, QUIC, most game and VoIP traffic. Remember UDP has no flags or handshake — the output lines are one packet each, and "no reply" is a finding, not an error message.
🏷️ `#filter` `#protocol`
### `icmp` — ping and the error messages that matter
```bash
tcpdump -n -r capture.pcap 'icmp'   # echo request + echo reply
```
ICMP is also how the network tells you things: destination unreachable, fragmentation needed, TTL exceeded. When a TCP connection "just hangs", an `icmp` capture is often where the explanation is sitting. (`icmp6` is the IPv6 sibling primitive.)
🏷️ `#filter` `#protocol`
### `arp` — who claims to be which address
```bash
tcpdump -n -r capture.pcap 'arp'    # ARP, Request who-has 192.168.1.1 tell 192.168.1.10
```
ARP has no ports and no IP header — filters like `port` or `tcp` can never match it, which is why "the box is up but nothing connects" captures should start with `arp` and `host` (which does match ARP) before you blame TCP.
🏷️ `#filter` `#protocol`
### `vlan` — packets inside an 802.1Q tag; it *shifts* the rest of the filter
```bash
tcpdump -n -r capture.pcap 'vlan'           # 1 packet: the tagged TCP flow
tcpdump -n -r capture.pcap 'vlan and tcp'   # …and only now does tcp match inside the tag
tcpdump -n -r capture.pcap 'vlan 100'       # just VLAN id 100
```
Verified both halves: bare `tcp` skipped the tagged packet entirely; `vlan and tcp` matched exactly it. `vlan` is not a passive label — it changes where every following primitive looks, so it must come *first* in the expression.
🏷️ `#filter` `#protocol` `#gotcha` `#must-know`

---

## 🧩 Combining filters

### `and` — both conditions (often implicit)
```bash
tcpdump -n -r capture.pcap 'tcp and dst port 80'   # SYN + request: 2 packets
```
Juxtaposition means `and` too (`tcp dst port 80` is the same filter), but writing it out is what keeps a long filter readable at 2 a.m. Precedence is *not* the C-like kind you might assume — when in doubt, parentheses (two entries down) say what you mean.
🏷️ `#filter` `#logic` `#must-know`
### `or` — either condition
```bash
tcpdump -n -r capture.pcap 'port 53 or port 123'   # DNS pair + the NTP packet: 3
```
The union tool. Watch the classic slip: `port 53 or 123` is a syntax error (verified: a bogus expression is rejected at startup with a parse error, exit non-zero, *before* any capture begins — filters fail fast, which is the good news).
🏷️ `#filter` `#logic`
### `not` — exclude the noise
```bash
tcpdump -n -r capture.pcap 'not tcp'   # 7 packets: everything except the 5 bare-tcp ones
sudo tcpdump -i eth0 -n 'not port 22'  # capture without your own SSH session filling the file
```
`not port 22` while capturing over SSH is the single most useful `not` in the field: without it, the capture of the problem includes the traffic of you looking at the problem. `!` is accepted as a synonym for `not`.
🏷️ `#filter` `#logic`
### Parentheses and `ether host` — say exactly what you mean
```bash
tcpdump -n -r capture.pcap 'host 192.168.1.10 and (port 80 or port 22)'   # 4 packets — the reply ACK matches too
tcpdump -n -r capture.pcap 'ether host 11:22:33:44:55:66'                # by MAC, either direction
```
Two verified lessons in one entry. First, the parentheses group the `or` *inside* the host condition — and the count is 4, not 3, because `host` matches both directions, so the server's ACK (dst = our host, port 80) is in. Second, `ether host` filters at layer 2 — the only way to follow a host whose IP is changing (DHCP churn) or to isolate one talker on a shared segment. Escape parentheses from the shell with quotes around the whole filter, as shown.
🏷️ `#filter` `#logic` `#gotcha`

---

## 💾 Capture files

### `tcpdump -w file.pcap` — write packets to disk, uninterpreted
```bash
sudo tcpdump -i eth0 -w incident.pcap 'host 203.0.113.80'
tcpdump -n -r fixture.pcap -w tcp-only.pcap 'tcp'   # verified: re-filtering a file into a file works too
```
`-w` stores the raw packets (with link-layer headers) for later dissection in tcpdump or Wireshark — the text output is *not* what's saved. A filter still applies before writing. Our verification used the second form: reading the fixture and writing only its TCP packets produced a valid pcap that read back with exactly the filtered count.
🏷️ `#files` `#capture` `#must-know`
### `tcpdump -r file.pcap` — read a capture back, with any filter
```bash
tcpdump -n -r capture.pcap 'udp'        # re-interrogate the same evidence, new question
tcpdump -n -r capture.pcap              # everything, decoded the default way
```
The read side is where most analysis actually happens, and it is the side this whole sheet was verified on: every filter above was proven by reading the fixture with `-r`. Files written by Wireshark/tshark read fine here and vice versa — pcap is the shared format (pcapng is also read by this build).
🏷️ `#files` `#must-know`
### `tcpdump -c N` — stop after N packets
```bash
tcpdump -n -r capture.pcap -c 3    # verified: exactly the first 3 matching lines, then it exits
```
On a live capture `-c` is the difference between "grab a sample" and "forgotten process filling the disk". With `-r` it paginates a file. Either way the count applies *after* the filter.
🏷️ `#files` `#capture`
### `-C size -W count` — rotate by size, keep a ring of files
```bash
sudo tcpdump -i eth0 -w cap.pcap -C 100 -W 5    # cap.pcap0 … cap.pcap4, 100 MB each, oldest reused
```
Verified against a >2 MB regenerated fixture: `-C 1 -W 3` produced exactly `rot.pcap0`, `rot.pcap1`, `rot.pcap2` and stopped adding files. Two verified sharp edges: the size unit is **1,000,000 bytes** and this build rejects fractional values outright (`tcpdump: invalid file size 0.001`), and rotation files get a bare number suffix — no dot.
🏷️ `#files` `#rotation` `#gotcha`
### `-G seconds` — rotate by time, with strftime names
```bash
sudo tcpdump -i eth0 -w 'cap-%Y%m%d-%H%M%S.pcap' -G 3600    # one file per hour, timestamped names
```
Verified with `-G 5` over the fixture: the output file was created through the strftime template (`t-53.pcap` for `-w 't-%S.pcap'`). `-G` rotates on wall-clock boundaries of the template, not "every N seconds since start" in the naive sense — pick a template whose finest field matches your rotation period, or files merge.
🏷️ `#files` `#rotation`

---

## 🔍 Reading the output

### `-v` / `-vv` / `-vvv` — verbosity buys decoded detail
```bash
tcpdump -nv -r capture.pcap 'icmp'    # adds ttl, id, offset, flags, proto, length per packet
tcpdump -nvvv -r capture.pcap 'icmp'  # …and fully decodes the payload protocol fields
```
Verified: plain output hid the TTL; `-v` showed `ttl 64` on every line, and `-vvv` spelled out the ICMP decode. The cost is volume — verbosity is per-packet, so raise it *after* a filter has shrunk the stream, not before.
🏷️ `#output`
### `tcpdump -X` — hex and ASCII, side by side
```bash
tcpdump -nX -r capture.pcap 'port 8080'   # 0x0000:  4500 0034 … offset hex dump with ASCII gutter
```
`-X` dumps packet content (from the IP header down) as offset hex with an ASCII column; `-x` is hex only, `-xx`/`-XX` start from the link-layer header. This is the view for "the parser says one thing, the bytes say another" — protocol debugging at the level where lies are impossible.
🏷️ `#output` `#debug`
### `tcpdump -A` — payload as plain ASCII
```bash
tcpdump -nA -r capture.pcap 'dst port 80'   # …GET /index.html HTTP/1.1  Host: example.com…
```
Verified on the fixture's HTTP packet: the request line and headers print as readable text, interleaved with the packet headers. For cleartext protocols (HTTP, SMTP, DNS is binary, don't) this is the fastest "what did it actually ask for" check there is. Note what `-A` really prints (verified): each packet *minus its link-layer header*, in ASCII — so the IP and TCP headers show up first as a line or two of garbage characters (`E..W.8..@..` above the request) before the payload text. Combine with `-s 0` (last entry) so nothing is cut off mid-request.
🏷️ `#output` `#debug` `#must-know`
### `-e` and `-tttt` — link-layer headers and real timestamps
```bash
tcpdump -ne -r capture.pcap 'arp'     # 11:22:33:44:55:66 > ff:ff:ff:ff:ff:ff, ethertype ARP …
tcpdump -n -tttt -r capture.pcap      # 2025-12-05 05:46:40.000000 — full date, not just time of day
```
Verified both: `-e` exposed the source and broadcast MACs on the ARP line (invisible without it), and `-tttt` turned the default `05:46:40.000000` into a full dated timestamp. The timestamp family is a ladder: `-t` none, `-tt` epoch, `-ttt` delta between packets, `-tttt` dated, `-ttttt` delta from the first packet.
🏷️ `#output`
### `-s snaplen` — how much of each packet you keep (and `-l` for pipes)
```bash
tcpdump -n -r capture.pcap -s 0 'tcp'          # -s 0 = full packets (this build's default is already 262144)
tcpdump -nX -r capture.pcap -s 40 'port 8080'  # verified: dump stops at 40 bytes — headers only
sudo tcpdump -i eth0 -n -l 'port 53' | tee dns.log   # -l line-buffers stdout so the pipe sees packets live
```
Snaplen is a silent-data-loss knob: too small and payloads are truncated *in the file* (`-A`/`-X` then show you a request with its end missing, marked only by the length fields). The old default of 68/96 bytes still lurks in scripts and other tools' defaults; modern tcpdump defaults to 262144, which the fixture's read banner confirms. `-l` is the companion for scripting: without it, piped output is block-buffered and your `grep` sees nothing until the buffer fills (verified working over the fixture: `-l` streamed both ICMP lines through the pipe immediately).
🏷️ `#output` `#scripting` `#gotcha` `#must-know`

---

## ⚠️ Implementation notes

- Verified on **tcpdump 4.99.4 / libpcap 1.10.4 (Linux, Ethernet captures)** against the fixture described at the top; the assertion script (44 checks, all passing) and fixture generator are kept with the project's records.
- Live capture (`-D`, `-i lo`, `-i any`) was attempted in the verification sandbox and refused by the kernel — `Operation not permitted`, no CAP_NET_RAW — so those three entries rest on the tool's own `-h` text and man page, and every behavior that *can* be exercised through `-r` was. Nothing in this sheet claims a live capture we did not make.
- Filter semantics proven here and worth repeating: bare `tcp`/`udp` do not match inside a VLAN tag (write `vlan and tcp`); `host` and `net` match ARP as well as IP; `-C` sizes are whole millions of bytes in this build.
- Windows WinDump/Npcap and older tcpdump builds share the filter language; output wording and a few defaults (snaplen!) differ by version — check `tcpdump --version` before quoting this sheet at another machine.

## Contributing

Found an error, or a case worth adding? Open an issue or a PR. Before submitting a command, please actually run it and note your `tcpdump --version` — this sheet only prints what has been executed, or says plainly when it hasn't.

## License

MIT © 2026 Guangyi Zhao
