# Unbound statistics review (2026-12-09)

All checks were read-only and were run at 19:58–20:20 UTC on 2026-12-09.
Times are UTC, which is also Europe/Dublin time in December. The data covers
the 23.5 hours (84,511 s) since Unbound restarted on 2026-12-08 at
20:30:01. OPNsense `26.7.10p2`, Unbound `1.26.2`, Dnsmasq `2.93`.

Sources:

- `unbound-control stats_noreset`, `get_option`, `dump_infra`, and
  `dump_cache` (record counts only)
- The OPNsense Unbound query log in `/var/unbound/data/unbound.duckdb`
- The last 260 MB of the AdGuardHome query log. It covers the whole period.
- Generated Unbound and Dnsmasq configuration, the AdGuardHome YAML, the
  resolver log, and the configd log

## Summary

Unbound had no active fault. There were 23 `SERVFAIL` log entries in the
period. Before the 2026-12-08 firewall repair, there were 8,514 over 16 days
([WAN UDP DNS reply loop](wan-udp-dns-reply-loop-2026-11-23.md#historical-unbound-failure-counts)).
`requestlist.exceeded` and `requestlist.overwritten` were zero,
`requestlist.max` was 33, and `tcpusage` was zero.

| Metric | Value |
| --- | ---: |
| Queries (`total.num.queries`) | 174,766 (2.1 per second) |
| Query source | `127.0.0.1` (AdGuardHome) only |
| `num.cachehits` / `num.cachemiss` | 11,426 / 163,340 (6.5% hits) |
| Answered from cache, according to the query log | 2,921 of 167,396 (1.7%) |
| Prefetches / expired answers served | 92 / 606 |
| Recursion time, average / median | 91 ms / 44 ms |
| Query-log resolve time, p90 / p99 | 171 ms / 1,174 ms |
| `num.queries_discard_timeout` | 133 |
| Query-log `NXDOMAIN` / `SERVFAIL` | 18,931 / 9 |

Unbound's cache held 1,317 unexpired rrsets and 885 messages. The low hit
rate is explained in
[Cache layers](../operations/opnsense-current-non-default-config.md#cache-layers).
AdGuardHome caches in front of Unbound and is the effective cache. On
2026-12-09, it was decided to keep both layers.

Default-zone forwarders in `dump_infra`:

| Forwarder | Path | Smoothed RTT | RTO | Recent timeouts |
| --- | --- | ---: | ---: | --- |
| `1.0.0.1` | WARP | 23 ms | 51 ms | 0 |
| `1.1.1.1` | Direct WAN | 56 ms | 228 ms | 0 |
| `2620:fe::10` (Quad9) | Direct WAN IPv6 | 229 ms | 721 ms | 3 A, 2 other |
| `8.8.8.8` | Direct WAN | 287 ms | 1,271 ms | 0 |

Unbound picks among the servers whose RTT is within 400 ms of the fastest.
Most queries therefore went to the two Cloudflare addresses, and Google and
Quad9 served mainly as fallbacks. These RTTs include each forwarder's own
recursion time for names that were not in its cache.
[Unbound server selection](https://unbound.docs.nlnetlabs.nl/en/latest/reference/history/info-timeout-server-selection.html).

## Findings and decisions

The user ranked resilience during an outage as the only criterion. Each
finding was judged on that basis.

### Python module and reload

OPNsense always loads the Python module. A manual reload after native config
generation stopped Unbound on 2026-12-08. The rule now in place is to apply
Unbound changes only with the native restart. See
[Applying Unbound changes](../operations/opnsense-current-non-default-config.md#applying-unbound-changes).

### Double cache and rrset cache size

The two caches expire at about the same time, so Unbound's cache, prefetch,
and serve-expired are mostly idle. Both layers are kept, because
AdGuardHome's optimistic cache keeps answering while Unbound restarts. The
4 MB `rrset-cache-size` is smaller than the 50 MB `msg-cache-size`. That
matters only if Unbound becomes the only cache. See
[Cache layers](../operations/opnsense-current-non-default-config.md#cache-layers).

### Slow upstream answers and `discard-timeout`: no change

With `discard-timeout: 1900`, Unbound sends no reply for a request that has
waited longer than 1.9 s, but keeps resolving it. It counted 133 such
requests. AdGuardHome's `upstream_timeout` is 10 s. In the AdGuardHome log, 338 uncached
queries took longer than 1.9 s:

| Elapsed in AdGuardHome | Queries | Final RCODE |
| --- | ---: | --- |
| 1.9–3 s | 18 | all `NOERROR` |
| 3–9 s | 198 | all `NOERROR` |
| 9 s or more | 122 | 117 `NOERROR`, 5 `SERVFAIL` |

Most were names on authoritative servers in China, such as `quark.cn`,
`sinaimg.cn`, `bcebos.com`, and `njarti.edu.cn`, plus `www.ups.com`.
AdGuardHome also caches `SERVFAIL`: 38 of the 44 `SERVFAIL` replies in the
sample came from its cache. A shorter `upstream_timeout` would turn slow
successes into `SERVFAIL` replies that AdGuardHome then caches, so the 10 s
timeout stays. A suggestion made earlier in the review to cut the timeout to
3–4 s was withdrawn after this data was checked.

### `harden-dnssec-stripped: no`: keep it off

The option governs zones covered by a trust anchor, which here is the root.
When it is on, Unbound requires valid DNSSEC data and marks the zone bogus if
that data is missing or the DNSKEY does not validate. When it is off,
Unbound treats that zone as insecure and keeps resolving. Turning it off
allows a downgrade attack that disables validation.
[unbound.conf](https://unbound.docs.nlnetlabs.nl/en/latest/manpages/unbound.conf.html).

If the root DNSKEY did not validate, for example because the clock was wrong
after a reboot, turning the option on would make every lookup return
`SERVFAIL`. With it off, Unbound keeps resolving without validation. Since
resilience is the deciding criterion, the setting stays off. Validation still
works normally: in the period, the query log recorded 7,951 answers as
secure, 158,689 as insecure, and one as bogus. None of the 22 names checked had a DS
record at `1.1.1.1`. They were the public Dnsmasq-forwarded zones, plus the
registrable parent of each subdomain zone, so this option does
not affect them either way. Examples include `chatgpt.com`, `taobao.com`,
`telegram.org`, `youtube.com`, and `googleapis.com`. As a control,
`cloudflare.com` returned a DS record.

### Unwanted `.localdomain` lookups: documented, no router change

Clients appended the DHCP search domain `localdomain` to short names. Unbound
forwarded these lookups to Dnsmasq, which returned `NXDOMAIN` with a 5 s TTL.
The short TTL means the same names were queried again within seconds.

| Name | Queries | Client |
| --- | ---: | --- |
| `wpad.localdomain` | 20,125 | Charles-PC, on two temporary IPv6 addresses with Charles-PC's MAC address |
| `cryptad-codex-docker.localdomain` | 4,301 | Xiaoyus-MBP (`192.168.1.115` and its ULA address) |
| `zai-ie-docker.localdomain` | 4,291 | Xiaoyus-MBP |
| `_stun._udp.syncthing.net.localdomain` | about 1,600 | Six Syncthing clients |

The WPAD lookups come from Windows automatic proxy detection. They cannot be
used to hijack the proxy through DHCP, because the generated Dnsmasq
configuration ignores a client that asks for the hostname `wpad`
(`dhcp-name-match=set:wpad-ignore,wpad` and
`dhcp-ignore-names=tag:wpad-ignore`). No lease had that name. The two Docker
names are SSH hosts in the Mac's `~/.ssh/known_hosts`. The process that looks
them up about every 40 seconds was not identified. The user chose not to add
an AdGuardHome rule and not to trace the Mac process.

### AdGuardHome query log size: no change

`querylog.interval` is `90d` with file logging enabled. `querylog.json` was
12.6 GB, and the rotated `querylog.json.1`, last written on 2026-10-04, was
12.5 GB. ZFS compression reduced their size on disk to 5.1 GB. The root
dataset used 24.5 GB and had 77 GB free. Rotation limits growth, so the user
chose to keep the 90-day retention.

### Microsoft telemetry retries: client side only

AdGuardHome blocks `mobile.events.data.microsoft.com` with the rule
`||mobile.events.data.microsoft.com^`. It uses `blocking_mode: default` and
`blocked_response_ttl: 300`. Charles-PC (`192.168.1.29` and its IPv6
addresses) still asked for that name's A, AAAA, and HTTPS records about
every 4–5 seconds. That came to about 79,000 queries, 13% of all
AdGuardHome queries in the period. This makes the log noisy but does not
affect resilience. Only a change on Charles-PC can stop it.

### Extended statistics: not enabled

`extended-statistics` is off. The OPNsense query log already records RCODE,
resolve time, and DNSSEC status for each query. Turning extended statistics
on would require an Unbound restart, so it was not done.

### Home Assistant PTR sweeps: recorded only

`home-assistant` (`192.168.1.183`) sent 7,790 reverse lookups for LAN
addresses. AdGuardHome answered 7,766 of them with `REFUSED`. No change was
made.

Related:
[DNS services](../operations/opnsense-current-non-default-config.md#dns-services),
[DNS recovery after power loss](post-power-loss-dns-2026-12-04.md).
