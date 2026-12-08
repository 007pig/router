# WAN UDP DNS reply loop

Observed 2026-11-23, 16:16–16:20 Europe/Dublin (UTC). Router, modem, and
Shelly diagnostics were read-only.

## Cause of the DNS failures

The OPNsense WAN rule `Codex WAN UDP/53 state cap` matches IPv4 UDP requests
from the firewall's WAN address to destination port 53. Its loaded PF rule
contains `reply-to (igc0 192.168.0.1)` and `keep state (max 1024)`. The
state for a test lookup to `1.1.1.1:53` carried that rule's label
`13e15b7e-3144-4d6c-a22c-138ece890800` and
`reply-to: 192.168.0.1@igc0`.

The public DNS reply arrived on `igc0` with a valid UDP checksum. The
Ethernet addresses then reversed as OPNsense forwarded the same IPv4 packet
back to the Connect Box. It returned again with the same IP ID, UDP ports,
and DNS transaction ID. TTL decreased from 57 to 56, 55, and 54 across
successive frames. The test socket timed out. Its PF state counted one
outbound packet and 29 inbound matches at the time of inspection. The
rule counter showed zero state-limit hits in the later snapshot.

| Test | Observed result |
| --- | --- |
| Router to `1.1.1.1` and `8.8.8.8` via WAN, UDP/53 | Queries timed out despite replies reaching `igc0` |
| Router to those same resolvers via WAN, TCP/53 | Queries succeeded |
| Router to `1.0.0.1` via WARP, UDP/53 | Queries succeeded |
| Unbound `127.0.0.1:5353` and LAN DNS on both address families | `example.com` returned `SERVFAIL` during testing |
| Mac HTTPS | `example.com` and `www.iana.org` failed to resolve, `www.google.com` returned 200, and fixed-address IPv4 and IPv6 tests worked over WARP |

Unbound forwards general queries to `1.1.1.1` and `1.0.0.1`. During the
incident its infrastructure cache recorded timeouts and an RTO of 120000 ms
for both forwarders. Its log reported that no configured forward server was
usable for the failing queries. Direct UDP probes to the WARP-routed
`1.0.0.1` succeeded while that cached state was present. At 16:20:21, LAN
DNS still returned `SERVFAIL` for `example.com` and `www.iana.org`.

## WAN events

The IPv4 monitor logged a transition to down at 15:10:37 and reported
`Offline` at 16:16:26. The WAN Ethernet link also renegotiated three times
between 16:06 and 16:10. The IPv4 monitor returned to normal at 16:17:09.
At 16:20:21, all four gateway monitors were Online. WAN and LAN Ethernet
were observed at 1 Gbit/s full duplex, and a read-only Shelly query showed
the modem's outlet on. The modem's management page responded to HTTP.
The cause of the earlier WAN and Ethernet events remains unverified.

Related [firewall policy](../operations/opnsense-current-non-default-config.md#firewall-policy)
and [DNS services](../operations/opnsense-current-non-default-config.md#dns-services).

## `item.taobao.com` lookup failure on 2026-12-08

At 19:43:43 Europe/Dublin (UTC), Unbound logged `SERVFAIL` for both A and
AAAA lookups for `item.taobao.com`, with an upstream timeout in the default
forward zone (`.`). AdGuardHome logged replies to the Mac's LAN IPv4 and IPv6
addresses with no answer records, including `SERVFAIL` and empty `NOERROR`
responses. At 19:45:46, AdGuardHome still served cached `SERVFAIL` for both
record types. These results came from decoding the DNS headers in the
domain-specific entries from the last 15,000 lines of the query log.

By 19:47:11, the macOS system resolver, both Tailscale DNS listeners and
both OPNsense LAN DNS listeners returned usable A and AAAA records. The
CNAME chain ended at `item.taobao.com.queniuak.com` and returned eight IPv4
and two IPv6 addresses. Direct HTTPS from the Mac returned HTTP 200 on
both address families. Direct queries to Unbound on port 5353 and Dnsmasq
on port 53053 also succeeded during follow-up testing.

At 19:49:03, a capture of eight WAN packets reproduced the reply loop for
an A lookup of this exact name sent to `1.1.1.1` over UDP. The answer arrived
on `igc0` and OPNsense sent it back to the Connect Box. The same DNS
transaction ID (`32508`), IPv4 ID (`49112`) and UDP ports recurred as the TTL
decreased from 58 to 52. The test query timed out. The loaded WAN UDP/53
rule still had `reply-to (igc0 192.168.0.1)`. A TCP query to `1.1.1.1` and
both UDP and TCP queries to `1.0.0.1` via WARP succeeded during testing.

Unbound forwards `taobao.com` to Dnsmasq at `127.0.0.1:53053` and logs the
19:43 failure against its default forward zone. Both resolver paths use
`1.1.1.1` and `1.0.0.1` upstream. The logs establish the timeout and cached
failures seen by the Mac. Which upstream attempts failed at 19:43 and why
the working WARP-routed path did not supply an answer at that time remain
unverified. Diagnostics were read-only.

### Mac resolver cross-check

The Mac's `mDNSResponder` log shows that it retransmitted the initial A and
AAAA queries at 19:43:42. At 19:43:43 the replies received from Tailscale's
`100.100.100.100` had RCODE `NOERROR` and zero answer records. At 19:45:46,
the Mac received `SERVFAIL` for both record types from both Tailscale DNS
listeners. This aligns with the upstream timeout and the cached failures
in the router logs. A direct WAN probe for this exact name reproduced the
reply loop at 19:49. The per-query logs leave the original public upstream
attempts and the reason `1.0.0.1` could not cover them unresolved.

A later Mac lookup at 20:14:56 sent A and AAAA queries to `100.100.100.100`.
Within about 30 ms, the Mac received `NOERROR` with eight IPv4 and two IPv6
addresses. AdGuardHome recorded positive A and AAAA replies to the Mac at
the same time, and Unbound had no new `SERVFAIL` entries through 20:17:27
after the 20:02 firewall repair. Immediate retests of both WAN and WARP DNS
paths succeeded for this name, and HTTPS from the Mac returned 200 over
both address families. These records establish successful system DNS for
the 20:14:56 lookup. The result of any browser-specific lookup is unknown.

### Firewall rule follow-up on 2026-12-08

On OPNsense `26.7.10p2`, the saved `Codex WAN UDP/53 state cap` rule is a
quick IPv4 **out** rule on WAN, from the firewall's WAN address to any
UDP/53 destination. It has `max=1024`, a blank `replyto` field, and
`disablereplyto=0`. The installed `FilterRule::convertReplyTo()` maps that
default to the interface's gateway and accepts `out` as a direction for
the automatic clause. The resulting `reply-to (igc0 192.168.0.1)` sends
replies for these router-originated states back to the Connect Box. The
same rule UUID appears in a saved configuration with a 2026-05-31 revision.
The earliest observed packet loop is the 2026-11-23 capture above.
[OPNsense Firewall Rules](https://docs.opnsense.org/manual/firewall.html).

The follow-up used `example.com` to compare transports from OPNsense.

| Route and resolver | UDP/53 | TCP/53 |
| --- | --- | --- |
| Direct WAN to Cloudflare `1.1.1.1` | Timed out | `NOERROR` |
| Direct WAN to Google `8.8.8.8` | Timed out | `NOERROR` |
| WARP to Cloudflare `1.0.0.1` | `NOERROR` | `NOERROR` |

The two new WAN UDP states had the rule's UUID and
`reply-to: 192.168.0.1@igc0`. After one outgoing request each, PF counted
30 and 62 incoming matches, respectively. The rule had three active states
and zero state-limit hits after the tests.

The WARP gateway's one-minute ICMP history shows 0% loss to `1.0.0.1`
around 19:43, with no gateway alarm transition near the incident. This
measures ICMP reachability. Which DNS attempts Unbound sent to `1.0.0.1`
at 19:43 remains unknown. Unbound's current lookup lists show the original
`item.taobao.com` name using Dnsmasq and both external CNAME targets using
the default forwarding zone. In the follow-up, Unbound listed a 120-second
RTO for `1.1.1.1` and a 43 ms RTO for `1.0.0.1` when looking up the targets.

The per-rule **Disable reply-to** option is the narrow configuration fix.
A comparison using the installed generator in memory showed that setting
`disablereplyto=1` omits `reply-to`. The equivalent single PF rule passed
`pfctl -n` syntax validation with `max 1024` and its adaptive timeouts intact.
The active rule still had `reply-to` after validation. The acceptance check
for a future change is a fresh direct-WAN UDP query with a valid answer and
a new matching PF state without `reply-to`.

## Repair applied on 2026-12-08

At 20:02 Europe/Dublin (UTC), **Disable reply-to** was enabled on
`Codex WAN UDP/53 state cap` (`13e15b7e-3144-4d6c-a22c-138ece890800`).
OPNsense validated the rule field and applied it with its native firewall
reload (`configctl filter reload skip_alias`). The saved configuration
comparison showed only `disablereplyto` changing from `0` to `1`, plus the
normal revision metadata. The runtime rules differed only by removal of
that rule's `reply-to` clause. `max 1024` and the adaptive timeout values
remained present. The protected pre-change backup is on OPNsense at
`/conf/config.xml.pre-wan-udp53-disable-replyto-20261208-200216`.

At 20:03:16, a fresh `example.com` UDP query to `1.1.1.1` returned two A
records in 14 ms. The two-packet WAN capture showed the outgoing request
and incoming answer. The matching new PF state was created by the same
rule and showed `1:1` packets with no `reply-to`. Direct WAN UDP queries
for `item.taobao.com` at `1.1.1.1` and for `example.com` at `8.8.8.8`
also succeeded. WARP UDP DNS at `1.0.0.1` returned a normal answer.

Unbound and the OPNsense LAN listener returned eight A and two AAAA
records for `item.taobao.com`. The Mac's system resolver returned both
address families, and its direct IPv4 and IPv6 HTTPS requests each
returned HTTP 200. Unbound's default-zone infrastructure cache also
recorded a new UDP response time for `1.1.1.1` with an RTO of 1432 ms,
down from 120 seconds during the failure.

## Historical Unbound failure counts

The audit used the 16 daily resolver logs from 2026-11-23 through the
2026-12-08 20:02:16 UTC repair. There were 8,514 Unbound `SERVFAIL` log
entries across 1,096 queried names. The default forwarding zone (`.`)
accounted for 8,221 entries (96.6%). The counts describe log entries.
Repeated requests and different record types for the same name can
produce multiple entries, and routine successful replies were outside
these resolver logs.

| Failure logged before the repair | Entries |
| --- | ---: |
| Default zone had no usable forwarder | 6,636 |
| Default-zone upstream timeout | 1,468 |
| Default-zone upstream returned `SERVFAIL` | 100 |
| Other default-zone messages | 17 |
| Specific forwarding zones, DNSSEC proof checks, and other entries | 293 |

Of the default-zone timeouts, 1,258 lines carried no upstream address, 208
mentioned `1.0.0.1`, and two mentioned `127.0.0.1`. The list of forwarders
was `1.1.1.1` via WAN and `1.0.0.1` via WARP. The log describes why the
query failed or why no forwarder was eligible, and lacks a per-attempt
packet trace. [Unbound failure logging](https://unbound.docs.nlnetlabs.nl/en/latest/manpages/unbound.conf.html#unbound-conf-log-servfail).

Three bursts grouped by at most 60 seconds between default-zone failures
accounted for 6,581 entries (77.3% of all logged failures). All timestamps
below are UTC. The after-recovery column starts when both IPv4 gateway
ICMP alarms had returned to normal and ends at the end of the burst.

| Burst | Default-zone failures | After ICMP alarm recovery | Context |
| --- | ---: | ---: | --- |
| 2026-11-23 16:12:56–16:25:15 | 385 | 195 | Connect Box and WAN/WARP recovery. The WAN UDP reply loop was captured during this burst. |
| 2026-12-04 13:55:59–14:10:47 | 2,800 | 647 | Immediately after an OPNsense boot, with WAN Ethernet renegotiations and both gateways recovering. |
| 2026-12-04 14:56:47–15:08:55 | 3,396 | 2,371 | Within the power-loss recovery interval. The WAN UDP reply loop was reproduced in the follow-up. |

The packet captures establish loss of the direct-WAN UDP forwarder, while
the gateway and resolver evidence links the major bursts to periods when
the WARP path also degraded or Unbound had no usable forwarder. The WAN
rule reduced redundancy and could prolong DNS failure as the links
recovered. ICMP recovery timestamps do not establish when UDP DNS recovered,
and the counts cannot be assigned solely to the firewall rule.
[November IPv4 outage](connect-box-ipv4-outage-2026-11-23.md),
[December DNS recovery](post-power-loss-dns-2026-12-04.md),
[Unbound timeout backoff](https://unbound.docs.nlnetlabs.nl/en/latest/reference/history/info-timeout-server-selection.html).

At 20:09:49 on the repair date, Unbound had logged zero new `SERVFAIL`
entries since the rule change. In the AdGuardHome log sample covering
20:03:17–20:07:58, all 1,627 recorded replies had a DNS header and none
had RCODE 2. The sample included 175 uncached requests sent to Unbound.
The infrastructure cache showed both default forwarders responsive, with
RTOs of 60 ms for `1.1.1.1` and 50 ms for `1.0.0.1`. This gives a short
post-repair check with live traffic.
