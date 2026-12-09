# OPNsense Current Non-Default Configuration

Date: 2026-07-01
Last updated: 2026-12-08

This document records the current non-default OPNsense configuration observed
from the router. It is an operational inventory, with dated notes for changes
that materially affect the current operating model.

Related diagnostic incident:
[OPNsense High CPU from Recursive Unbound Search](opnsense-high-cpu-recursive-unbound-search.md).

Sensitive values are intentionally omitted. This includes passwords, private
keys, pre-shared keys, certificates, license data, email/account identifiers,
MAC addresses, and DHCPv6 DUID values.

## Inspection Sources

Sources used on 2026-07-01:

```sh
ssh root@192.168.1.1
```

Observed system state:

```text
hostname: router.localdomain
OPNsense: 26.1.10 (amd64), Witty Woodpecker
FreeBSD: 14.3-RELEASE-p15
timezone: Etc/UTC
system DNS: 1.1.1.1, 1.0.0.1
DNS override from WAN: disabled
```

Current validation on 2026-08-02 reports `OPNsense 26.7.1_1 (amd64)` on the
same `router.localdomain` host. The older version above remains the dated
2026-07-01 inspection baseline rather than being rewritten as if it had been
observed then.

Configuration and runtime sources:

- `/conf/config.xml`
- `ifconfig`
- `netstat -rn -f inet6`
- `/usr/local/sbin/configctl interface gateways status`
- `pfctl -sn`
- `pfctl -sr`
- `pfctl -t <alias> -T show`
- `/var/etc/radvd.conf`
- `/usr/local/etc/dnsmasq.conf`
- `/usr/local/sbin/configctl dnsmasq status`
- `/usr/local/sbin/configctl unbound check`
- `/usr/local/etc/rc.syshook.d/monitor/90-modem-watchdog`

Additional sources used on 2026-07-04 for the WAN link speed watchdog:

- `/usr/local/sbin/wan-link-speed-watchdog`
- `/usr/local/etc/cron.d/wan-link-speed-watchdog`
- `/var/db/wan-link-speed-watchdog.state`
- `/var/log/system/latest.log`
- `ifconfig igc0`

Additional sources used on 2026-07-04 for the Gateway ntfy alert syshook:

- `/usr/local/etc/rc.syshook.d/monitor/80-gateway-ntfy-alert`
- `/tmp/gateway-ntfy-alert.test.state`
- `/var/db/gateway-ntfy-alert.state`
- `/var/log/system/latest.log`
- `/usr/local/sbin/configctl interface gateways status`

The initial inventory was read-only. Later on 2026-07-01, LAN DHCPv4 and
DHCPv6 were migrated from ISC DHCP to Dnsmasq DHCP. Router Advertisements stayed
on `radvd`; no modem, WARP, Tailscale, AdGuardHome, Zenarmor, firewall, NAT, or
Shelly settings were intentionally changed as part of the DHCP migration.
After the Dnsmasq migration was validated, `os-isc-dhcp` and its orphaned
`isc-dhcp44-server` dependency were uninstalled.

Later on 2026-07-01 at router UTC time `11:55:00` through `12:06`, the 21
legacy filter rules were migrated to `Firewall -> Rules [new]` using the
OPNsense migration export/import model. The CSV import reported 21 inserted
rules, 0 updated rules, and 0 validation errors. No manual CSV corrections were
needed. After validation, all legacy filter rules were removed. Final rule
counts:

```text
legacy_filter_rules=0
new_filter_rules=21
```

No aliases, NAT, port forwards, DHCP/Dnsmasq, Router Advertisements, WARP,
Tailscale, AdGuardHome, Zenarmor, Connect Box, or Shelly settings were
intentionally changed during the firewall rules migration.

Later on 2026-07-01 at router UTC time `17:50` through `17:55`, a DNS-resolved
host alias named `ChatGPT_WARP_DISABLED` was added and included in
`warp_disabled`. This excludes the exact FQDNs `chatgpt.com`, `cdn.auth0.com`,
and `ws.chatgpt.com` from WARP policy routing for all `warp_hosts` clients.
This is a PF table / DNS-resolved IP exclusion, not HTTP Host or TLS SNI
filtering. Because these services use Cloudflare and CloudFront addresses with
low TTLs, the runtime table contents can change as OPNsense refreshes aliases.
At validation time, `ChatGPT_WARP_DISABLED` and the nested `warp_disabled`
runtime PF tables were populated with the current A/AAAA results. Existing
pre-change ChatGPT/Auth0 WARP states from `warp_hosts` clients were cleared
only for the current `ChatGPT_WARP_DISABLED` destinations so new sessions use
WAN/NAT66.

Later on 2026-07-04 at router UTC time `12:40` through `12:47`, a cron-based
WAN link speed watchdog was installed to notify when physical WAN interface
`igc0` is active but no longer negotiated as `1000baseT <full-duplex>`. The
notification target is the local ntfy server topic
`http://192.168.1.182/opnsense-alerts`. This is a notification-only watchdog:
it does not call Shelly, power-cycle the modem, change gateway monitoring,
modify WARP policy routing, or alter firewall/NAT rules.

Later on 2026-07-04 at router UTC time `13:59` through `14:05`, an OPNsense
Gateway Monitor syshook named `80-gateway-ntfy-alert` was installed to notify
when any affected gateway changes to down/offline or is restored Online. The
notification target is the same local ntfy topic
`http://192.168.1.182/opnsense-alerts`. This is notification-only: it does not
call Shelly, power-cycle the modem, change gateway monitoring, modify WARP
policy routing, or alter firewall/NAT rules.

Later on 2026-07-05 at router UTC time `08:58`, `ChatGPT_WARP_DISABLED`
was extended with `t0.gstatic.com`, `t1.gstatic.com`, `t2.gstatic.com`, and
`t3.gstatic.com`. The preferred wildcard form `*.gstatic.com` was not used
because the current OPNsense `host` alias validation accepts normal FQDNs via
`Util::isDomain()` and does not accept `*` in hostname labels; OPNsense
`isWildcard()` handling applies to IP wildcard/netmask values instead. A
pre-change backup was created at
`/conf/config.xml.pre-chatgpt-warp-disabled-gstatic-20260705-085815`. After
filter reload and alias refresh, the `ChatGPT_WARP_DISABLED` runtime PF table
contained the current `t0` through `t3` `gstatic.com` A/AAAA results, and the
nested `warp_disabled` table also contained those resolved addresses.

Later on 2026-07-06 at router UTC time `16:18`, `ChatGPT_WARP_DISABLED`
was extended with `images.openai.com`. A pre-change backup was created at
`/conf/config.xml.pre-chatgpt-warp-disabled-images-openai-20260706-161857`.
After filter reload and alias refresh, the current `images.openai.com` A/AAAA
results were present in both `ChatGPT_WARP_DISABLED` and nested
`warp_disabled`. Validation-time resolved addresses were `104.18.35.200`,
`172.64.152.56`, `2a06:98c1:3103::6812:23c8`, and
`2a06:98c1:310c::ac40:9838`.

Later on 2026-07-06 at router UTC time `17:08` through `17:29`,
`ChatGPT_WARP_DISABLED` was migrated from a DNS-resolved `host` alias to a
Dnsmasq-managed `external` alias with `expire=86400`. Unbound now forwards
`chatgpt.com`, `cdn.auth0.com`, `gstatic.com`, and `images.openai.com` to
Dnsmasq on `127.0.0.1:53053`; Dnsmasq has managed-alias `ipset` entries for
those domains that populate the external alias from observed DNS answers.
AdGuardHome remains the client-facing listener on TCP/UDP 53 and still forwards
to Unbound on `127.0.0.1:5353`.

During validation, domain-specific Dnsmasq `server=/domain/upstream` lines were
found to prevent reliable `ipset` table population in this setup. The final
configuration therefore sets Dnsmasq `no-resolv` and uses
`/usr/local/etc/dnsmasq.conf.d/codex-chatgpt-managed-alias-upstream.conf` for
global Cloudflare upstreams `1.1.1.1` and `1.0.0.1`. The Dnsmasq domain
overrides intentionally generate only `ipset=` lines. No DNS bypass block,
redirect, DoT block, Connect Box, Shelly, NAT66, WARP interface, or AdGuardHome
filtering-policy changes were made.

Two direct LAN pass rules were added before the WARP policy-routing rules:
`warp_hosts -> ChatGPT_WARP_DISABLED` for IPv4 and IPv6 with no gateway set.
These rules let currently populated managed-alias destinations use the normal
WAN/NAT66 path immediately without waiting for the parent `warp_disabled` table
to be regenerated. After Unbound target-zone cache flushes and clean queries,
returned A/AAAA addresses for `chatgpt.com`, `ws.chatgpt.com`,
`t0.gstatic.com`, and `images.openai.com` were all present in
`ChatGPT_WARP_DISABLED`. Existing PF states matching the populated alias
addresses were cleared narrowly; 37 states were dropped.

Later on 2026-07-18 at router UTC time `13:23` through `13:30`, a Dnsmasq
domain override matching `taobao.com` and all of its subdomain query names was
added to the existing Dnsmasq-managed `ChatGPT_WARP_DISABLED` external alias,
which is nested in `warp_disabled` and already has direct IPv4/IPv6 LAN pass
rules. The existing alias name was retained to avoid changing those firewall
rules. A literal `*.taobao.com` entry was not written because OPNsense host
aliases do not accept `*` in hostname labels. Unbound now forwards the
`taobao.com` zone to Dnsmasq on `127.0.0.1:53053`. No firewall rules, NAT
rules, WARP gateways, or interfaces were changed.

After Dnsmasq, Unbound, the filter, and aliases were reloaded, clean A/AAAA
queries for `taobao.com` and representative subdomain `www.taobao.com`
populated 20 validation-time IPv4/IPv6 destinations. Every returned address
was present in both `ChatGPT_WARP_DISABLED` and the nested `warp_disabled`
runtime PF table. Dnsmasq and Unbound configuration checks passed, and both
services were running.

This remains DNS-resolved IP policy routing rather than hostname or TLS SNI
matching. A deeper validation query for `item.taobao.com` populated its eight
IPv4 destinations in both aliases, but the final IPv6 destinations behind its
two-level external CNAME chain did not enter the managed alias even when the
AAAA query was sent directly to Dnsmasq. Therefore the configured domain
override matches wildcard subdomain queries, but complete traffic exclusion
still depends on Dnsmasq observing and importing each answer. The broader CNAME
target zones `alibabadns.com` and `queniuak.com` were not excluded because that
would affect destinations beyond the requested `taobao.com` namespace.

Later on 2026-07-20 at router UTC time `22:29`, Hetzner host
`46.62.154.231` was added directly to the `warp_disabled` network alias. This
keeps the Mac in `warp_hosts` for other destinations while routing connections
to this host through the normal WAN instead of Cloudflare WARP. A pre-change
backup was created at
`/conf/config.xml.pre-warp-hosts-20260720-222916`. The configuration passed
`xmllint`, and the filter and aliases were reloaded. The address was verified
in the configured alias, generated alias files, and loaded `warp_disabled` PF
table. An end-to-end `ssh hetzner` test then received the SSH banner,
authenticated successfully, and reported the direct WAN public IPv4
`37.228.238.194`; the corresponding PF state used WAN NAT address
`192.168.0.150` rather than WARP address `172.16.0.2`. No WARP hosts, firewall
rules, NAT rules, gateways, interfaces, DNS settings, or fail2ban settings were
changed.

Later on 2026-07-23 at router UTC time `04:47` through `04:50`, a Dnsmasq
domain override matching `tournamentsoftware.com` and all of its subdomain
query names was added to the existing Dnsmasq-managed
`ChatGPT_WARP_DISABLED` external alias. Unbound now forwards the
`tournamentsoftware.com` zone to Dnsmasq on `127.0.0.1:53053`. As with the
Taobao override, the root-domain zone form implements both the requested root
domain and wildcard-subdomain behavior; a literal
`*.tournamentsoftware.com` value was not written.

A pre-change backup was created at
`/conf/config.xml.pre-tournamentsoftware-warp-disabled-20260723-044718`.
Dnsmasq and Unbound configuration checks passed, both services were running,
and the generated Dnsmasq configuration contained
`ipset=/tournamentsoftware.com/ChatGPT_WARP_DISABLED`. Validation queries for
the root domain and `www.tournamentsoftware.com` returned IPv4
`193.110.189.179`, which was present in both `ChatGPT_WARP_DISABLED` and the
nested `warp_disabled` runtime PF table. Neither name had an AAAA record at
validation time. An HTTPS request from WARP client `192.168.1.115` received the
expected redirect, and its PF state used WAN NAT address `192.168.0.150`
instead of WARP address `172.16.0.2`. No firewall rules, NAT rules, WARP hosts,
gateways, or interfaces were changed.

On 2026-08-01, Storj and Backblaze WAN egress received two production changes.
`BACKBLAZE_NETWORKS` was created with the five Backblaze-published data-center
ranges `206.190.208.0/21`, `104.153.232.0/21`, `149.137.128.0/20`,
`45.11.36.0/22`, and `2605:72c0::/32`; it is nested in `warp_disabled`.
LAN quick-pass sequences `67/68` send `warp_hosts -> BACKBLAZE_NETWORKS` over
the default IPv4/IPv6 gateway before WARP sequences `71+`. No
`backblaze.com` Dnsmasq domain override was added, avoiding accidental bypass
for web/CDN addresses shared through Cloudflare. A representative Backblaze
data connection was observed on `igc0` and not `wg1`.

The same transaction added active WAN-out shaping without changing the two old
pipes or three disabled rules: pipe `10002` is 45 Mbit/s FQ-CoDel, queue
`20002` is its child, and sequences `10/20` match IPv4/IPv6 on WAN `out`.
FQ-CoDel uses target 5 ms, interval 100 ms, quantum 1500, limit 1000, flows
1024, and ECN. Backup/rollback ID: `20260801T160744Z`. The official
`os-zabbix7-agent 1.19` / `zabbix7-agent 7.0.28` was also installed with
deployment ID `20260801T162624Z`: it listens only on `192.168.1.1:10050`,
accepts the Zabbix Mac through PSK, runs with `AllowRoot=0`, denies
`system.run[*]`, and has a LAN rule blocking other sources. Secrets and PSK
values are not recorded here.

On 2026-08-03, a sustained Backblaze upload from `192.168.1.115` exposed that
the 45 Mbit/s WAN-out ceiling was still above the reliably available DOCSIS
upstream capacity. LAN ingress reached about 44.8 Mbit/s with a 51.6 Mbit/s
peak while `WAN_DHCP6` repeatedly reported loss/down. Multi-target probes from
the WAN DHCPv6 address showed 40–41.1% loss to the configured Cloudflare
monitor and 6.7–11.7% loss to Google/Quad9, with real IPv6 HTTPS timeouts.
Pausing Backblaze reduced WAN egress to about 0.5 Mbit/s; `WAN_DHCP6` recovered
at `2026-08-03T06:11:13Z`, and 540 dual-source/multi-target IPv6 probes plus 20
HTTPS requests completed without loss or timeout. Pipe `10002` was therefore
reduced from 45 to 35 Mbit/s while preserving its FQ-CoDel parameters and the
shared IPv4/IPv6 WAN-out rules. Runtime and basic IPv4/IPv6 connectivity checks
passed after reload. Pre-change rollback file:
`/conf/config.xml.pre-wan-shaper-35-20260803T062327Z`.

Later on 2026-08-03, sustained-load testing showed that 35 Mbit/s was still far
above the safe ceiling. Reducing pipe `10002` to 25 Mbit/s also failed when WAN
egress reached about 24 Mbit/s: a simultaneous 60-second test measured 38.3%
loss from the DHCPv6 WAN address and 35% loss from the SLAAC WAN address, while
IPv4 remained at 0% loss. At 18 Mbit/s, measured WAN egress averaged 17.81
Mbit/s and the six native-IPv6 source/target combinations lost 15-35% of their
packets; IPv4 again lost 0%. At 15 Mbit/s, Backblaze initially held WAN egress
near 14-14.7 Mbit/s and `WAN_DHCP6` remained offline with up to 76% rolling
loss. When Backblaze stopped transmitting during the same test, the gateway
recovered to 0% loss without an address, route, interface, or DHCPv6 change.
This same-session loaded/unloaded comparison confirms shared DOCSIS-upstream
congestion rather than a stale DHCPv6 lease or a dpinger-only false positive.

Pipe `10002` is therefore provisionally set to 12 Mbit/s. A five-minute
low-load validation averaged only 1.25 Mbit/s WAN egress and completed 300
probes for each of DHCPv6/SLAAC to Cloudflare, Google, and Quad9, plus 300 IPv4
probes, all with 0% loss. Backblaze had no active `149.137.0.0/16` state during
that run, so 12 Mbit/s has not yet passed a sustained Backblaze full-load test
and must not be described as the final maximum safe ceiling. Retained
pre-change rollback files for the successive trials are:

```text
/conf/config.xml.pre-wan-shaper-25-20260803T122057Z
/conf/config.xml.pre-wan-shaper-18-20260803T123123Z
/conf/config.xml.pre-wan-shaper-15-20260803T123733Z
/conf/config.xml.pre-wan-shaper-12-20260803T124406Z
```

Later on 2026-08-03, the provisional 12 Mbit/s experiment was retained as the
pre-change record above, but production moved to user-selected 45 Mbit/s class
isolation. Pipe `10002` now uses WF2Q+ with default/FRP/Backblaze queues
`20002/20003/20004`, weights `50/100/20`, and independent CoDel target 5 ms,
interval 100 ms, ECN. WAN-out rules are ordered FRP TCP to
`46.62.154.231:7000`, Backblaze IPv4, Backblaze IPv6, default IPv4, default
IPv6. With `net.inet.ip.fw.one_pass=1`, each packet enters only the first
matching class. The change is weighted sharing, not a Backblaze hard cap.

The transaction backup ID is `20260803T152217Z`; rollback through the PVE
repository's `configure-opnsense-storj-wan.sh` restores 12 Mbit/s FQ-CoDel but
removes class isolation. The user explicitly selected keeping 45 Mbit/s even if
sustained load again causes native-IPv6 loss or HTTPS timeout. This is not a
proven DOCSIS safe ceiling: WAN_DHCP6 loss/offline monitoring and alerts remain
enabled, and the deployment must not auto-reduce the rate or hide the problem.
The final no-change observation ran from `2026-08-03T15:59:33Z` through
`17:29:33Z` and passed 91/91 one-minute samples. FRP reconnect, pool-full,
remote work timeout, and class drops remained zero; public TCP, QUIC,
Dashboard, shaper, and the IPv6 gateway remained available. One DHCPv6 sample
reported 1% loss and then recovered. Backblaze produced only brief natural
traffic (about 1.46 Mbit/s peak), not the required 15-minute sustained window,
so weighted behavior under continuous class contention remains a follow-up.

On 2026-08-02, a guarded experiment attempted to add Storj CT106 IPv4
`192.168.1.185` and its stable EUI-64-derived ULA
`fde1:c8ad:df47:4fa0:be24:11ff:fec8:ec4` to `warp_hosts`, plus source-specific
sequence `69` to override the global Hetzner exception only for CT106. The
experiment also established that `wg1` MTU 1280 requires IPv4 MSS 1240 and
IPv6 MSS 1220; the previous family-agnostic legacy scrub at 1240 caused Linux
IPv6 TLS retransmission. With family-specific MSS, both Cloudflare traces
reported `warp=on`.

The target was not retained: FRP initially logged in through WARP but its
long-lived control session closed after roughly two to three minutes, followed
by repeated ten-second timeouts to Hetzner port 7000 while short HTTPS traces
still worked. Backup `20260802T063901Z` was restored. CT106 is therefore not a
current `warp_hosts` member, sequence `69` is absent, the original legacy MSS
configuration is restored, and CT106 FRP again uses WAN `igc0`. Hetzner remains
globally nested in `warp_disabled`; macOS, SSH, TeamTalk, and Backblaze behavior
is unchanged. Do not document or monitor the failed WARP target as production.

Migration backups retained on OPNsense:

```text
/conf/codex-dnsmasq-dhcp-migration-20260701-082142/
/conf/config.xml.codex-dnsmasq-dhcp-migration-20260701-082142
/conf/config.xml.codex-pre-model-dnsmasq-dhcp-20260701-084425
/conf/config.xml.codex-pre-isc-dhcp-plugin-uninstall-20260701-114036
/conf/codex-fw-rules-new-migration-20260701-115500/
/conf/config.xml.pre-fw-rules-new-20260701-115500
ZFS snapshot: zroot@pre-fw-rules-new-20260701-115500
/conf/codex-chatgpt-warp-exclusion-20260701-175015/
/conf/config.xml.pre-chatgpt-warp-exclusion-20260701-175015
/conf/config.xml.pre-chatgpt-warp-disabled-gstatic-20260705-085815
/conf/config.xml.pre-chatgpt-warp-disabled-images-openai-20260706-161857
/conf/config.xml.pre-chatgpt-dnsmasq-managed-alias-20260706-170829
/conf/config.xml.pre-chatgpt-dnsmasq-managed-alias-correction-20260706-171044
/conf/config.xml.pre-chatgpt-dnsmasq-managed-alias-global-upstream-20260706-172214
/conf/config.xml.pre-taobao-warp-disabled-20260718-132351
/conf/config.xml.pre-warp-hosts-20260720-222916
/conf/config.xml.pre-tournamentsoftware-warp-disabled-20260723-044718
/conf/backup/codex-storj-wan/20260801T160744Z/
/conf/backup/codex-zabbix-agent/20260801T162624Z/
/conf/backup/codex-storj-warp/20260802T063901Z/ (failed target, restored)
```

## Interface Inventory

Configured interfaces:

```text
WAN:
  OPNsense name: wan
  device: igc0
  IPv4: DHCP
  IPv6: DHCPv6
  DHCPv6 IA-PD length: 4

LAN:
  OPNsense name: lan
  device: igc1
  IPv4: 192.168.1.1/24
  IPv6: fde1:c8ad:df47:4fa0::1/64
  MTU: 1500

TAILSCALE:
  OPNsense name: opt1
  device: tailscale0
  enabled: yes

WAN_WARP:
  OPNsense name: opt2
  device: wg1
  enabled: yes

WireGuard group:
  OPNsense name: wireguard
  enabled: yes
```

Runtime addresses observed:

```text
igc0:
  192.168.0.150/24
  2a02:8084:2001:6600:2f0:cbff:feef:e549/64
  2a02:8084:2001:6600::b3/128

igc1:
  192.168.1.1/24
  fde1:c8ad:df47:4fa0::1/64

wg1:
  172.16.0.2/32
  2606:4700:110:8e08:fe8:72eb:5c58:1336/127

tailscale0:
  100.108.13.119/32
  fd7a:115c:a1e0::f437:d77/48
```

Current IPv6 operating model:

- WAN IPv6 is native through the Connect Box DS-Lite path.
- LAN IPv6 is ULA-only on `fde1:c8ad:df47:4fa0::/64`.
- General LAN IPv6 internet egress uses WAN NAT66.
- WARP policy-routing rules for `warp_hosts` are ordered before general NAT66.
- Native routed downstream LAN IPv6 through the Connect Box remains unusable.

Related background:
[OPNsense IPv6 over DS-Lite with Connect Box](../network/ipv6-dslite-opnsense-connectbox.md).

## Gateways

Configured gateway monitors:

```text
WAN_DHCP:
  interface: wan
  protocol: IPv4
  monitor: 1.1.1.1
  observed state: Online

WAN_DHCP6:
  interface: wan
  protocol: IPv6
  monitor: 2606:4700:4700::1111
  observed state: Online

WARP:
  interface: opt2 / wg1
  protocol: IPv4
  gateway: 172.16.0.1
  monitor: 1.0.0.1
  far gateway: enabled
  observed state: Online

WARP_IPV6:
  interface: opt2 / wg1
  protocol: IPv6
  gateway: 2606:4700:110:8e08:fe8:72eb:5c58:1337
  monitor: 2606:4700:4700::1001
  far gateway: enabled
  observed state: Online
```

The modem watchdog intentionally tracks only `WAN_DHCP`, not `WAN_DHCP6`.

## DNS Services

DNS service layout:

```text
AdGuardHome:
  enabled: yes
  listens on: TCP/UDP 53
  web UI listener observed: TCP 3000

Unbound:
  enabled: yes
  port: 5353
  DNSSEC: enabled
  failure logging (enabled 2026-10-24):
    log-servfail: yes
    val-log-level: 2
    verbosity: 1
    log-queries: no
    log-replies: no
  query forwarding:
    default zone (.) uses four explicit forwarders on port 53:
      Cloudflare 1.1.1.1 via direct WAN IPv4
      Cloudflare 1.0.0.1 via WARP IPv4
      Google Public DNS 8.8.8.8 via direct WAN IPv4
      Quad9 2620:fe::10 via direct WAN IPv6 (no threat blocking)
    localdomain -> 127.0.0.1:53053
    1.168.192.in-addr.arpa -> 127.0.0.1:53053
    0.a.f.4.7.4.f.d.d.a.8.c.1.e.d.f.ip6.arpa -> 127.0.0.1:53053
    chatgpt.com -> 127.0.0.1:53053
    cdn.auth0.com -> 127.0.0.1:53053
    gstatic.com -> 127.0.0.1:53053
    images.openai.com -> 127.0.0.1:53053
    taobao.com -> 127.0.0.1:53053
    tournamentsoftware.com -> 127.0.0.1:53053
    telegram.org -> 127.0.0.1:53053
    t.me -> 127.0.0.1:53053
    telegram.me -> 127.0.0.1:53053
    telegra.ph -> 127.0.0.1:53053
    YouTube domains listed in YouTube Direct WAN Routing -> 127.0.0.1:53053
  local zone type: transparent

Dnsmasq:
  enabled: yes
  DHCPv4 listener: UDP 67
  DHCPv6 listener: UDP 547
  DNS connector listener: TCP/UDP 53053
  no-resolv: enabled
  managed-alias upstream include:
    /usr/local/etc/dnsmasq.conf.d/codex-chatgpt-managed-alias-upstream.conf
  Router Advertisements: disabled

DHCPv4 DNS handed to clients:
  192.168.1.1

DHCPv6 DNS handed to clients:
  fde1:c8ad:df47:4fa0::1

System upstream DNS:
  1.1.1.1
  1.0.0.1
```

AdGuardHome remains the client-facing port-53 listener. Unbound remains on port
5353. Dnsmasq is not the primary DNS listener for LAN clients; it is the DHCP
server, a local DNS connector for DHCP-registered names, and the managed-alias
resolver for the WARP exclusion domains forwarded by Unbound.

On 2026-12-08, the Unbound **Use System Nameservers** setting was replaced
with the four explicit default addresses above. OPNsense system DNS still
uses the original Cloudflare pair. The new Google and Quad9 addresses
passed direct UDP and TCP probes, including signed DNS data and Taobao A
and AAAA queries. Quad9 uses the router's native upstream IPv6 path, which
does not depend on WAN IPv4 or WARP. All paths share the Connect Box and
the physical internet connection.
[OPNsense Query Forwarding](https://docs.opnsense.org/manual/unbound.html#query-forwarding),
[Quad9 service addresses](https://docs.quad9.net/services/#99910-no-threat-blocking).

The saved configuration was backed up at
`/conf/config.xml.pre-unbound-diverse-forwarders-20261208-202753`. Native
generation and `unbound-checkconf` succeeded. The cache-preserving
reload exited during Python DNSBL module initialization at 20:29:20 UTC.
`configctl unbound restart` restored service at 20:30:01 UTC with all four
upstreams. The running service had recent RTT samples for both new
upstreams and all 25 original named forwarding zones. A signed public DNS
answer had the AD bit set, the Mac's LAN name resolved over both address
families, and Taobao HTTPS returned 200 using both IPv4 and IPv6.

### Cache layers

AdGuardHome and Unbound both cache answers. AdGuardHome is the effective
cache. Unbound's cache hit rate is expected to stay low. Read-only settings and
statistics from 2026-12-09 19:58 UTC cover the 23.5 hours since Unbound
restarted on 2026-12-08 at 20:30:01 UTC:

```text
AdGuardHome:
  cache_enabled: true
  cache_size: 419430400
  cache_optimistic: true
  cache_optimistic_answer_ttl: 30s
  cache_optimistic_max_age: 12h
  upstream_dns: 127.0.0.1:5353
  upstream_timeout: 10s

Unbound:
  msg-cache-size: 50m
  rrset-cache-size: 4m (default)
  cache-min-ttl: 60
  prefetch: yes
  serve-expired: yes
  serve-expired-ttl: 86400
  serve-expired-reply-ttl: 30
  serve-expired-client-timeout: 1800
```

| Layer | Observation |
| --- | --- |
| AdGuardHome query log | 607,990 client queries: 67.3% answered from its cache, 24.6% filtered, and 51,282 not cached and sent to Unbound. Of those, about 30,000 were for `wpad.localdomain`, other names with the `.localdomain` suffix, or other local junk names. |
| Unbound statistics | 174,766 queries, all from `127.0.0.1`. `num.cachehits` was 6.5%. The OPNsense Unbound query log recorded 1.7% as answered from cache, 97.8% as recursion, 92 prefetches, and 606 expired answers. |
| Unbound answer TTLs | Of 163,725 recursive answers, 65.5% had a TTL of 60 seconds or less. |

AdGuardHome caches each answer for the remaining TTL that Unbound returns, so
both copies expire at about the same time. When AdGuardHome asks again,
Unbound's copy has usually expired as well. Unbound prefetches only when a
query arrives in the last 10% of a record's TTL, and AdGuardHome rarely asks
during that window. Unbound received about 116,000 more queries than the
AdGuardHome log shows as uncached. They are most likely background refreshes
from the optimistic cache. This is inferred from the difference in counts and
has not been traced query by query.

**Decision, 2026-12-09:** keep both cache layers. The only criterion that
counted was resilience during an outage. Approved Unbound changes are applied
with a restart, as described in
[Applying Unbound changes](#applying-unbound-changes). While Unbound restarts
or is down, AdGuardHome's optimistic cache keeps answering for names clients
have already looked up. That cover was available during the 41-second
Unbound outage on 2026-12-08. Making Unbound the only cache would give up
that cover.

How to read the statistics:

- Judge cache effectiveness from the share of AdGuardHome replies served from
  cache, not from Unbound's `num.cachehits`.
- Judge Unbound health from SERVFAIL log entries, upstream timeouts in
  `dump_infra`, `requestlist.exceeded`, `requestlist.overwritten`, and
  `num.queries_discard_timeout`.

If Unbound is ever made the only cache, change all of these together:

1. Turn off the AdGuardHome cache (`cache_enabled: false`).
2. Raise `rrset-cache-size` to about twice `msg-cache-size`, for example
   `100m` with the current `50m` message cache. Today's 4 MB rrset cache is
   adequate only because Unbound holds little data (1,317 rrsets were live on
   2026-12-09).
3. Set `serve-expired-client-timeout` to `0`, so expired data is answered
   immediately as it is today with AdGuardHome's optimistic cache.

That change would also remove the cache cover during Unbound restarts.

### DNSSEC hardening

The generated `advanced.conf` contains `harden-dnssec-stripped: no`, while
Unbound's default is `yes`. The option governs zones covered by a trust
anchor, which here is the root. When it is on, missing DNSSEC data or a
DNSKEY that does not validate makes that zone bogus. When it is off, Unbound
treats that zone as insecure and keeps resolving. Turning it off allows a
downgrade attack that disables validation.
[unbound.conf](https://unbound.docs.nlnetlabs.nl/en/latest/manpages/unbound.conf.html).

**Decision, 2026-12-09:** keep it off. Resilience during an outage was the
deciding criterion. If the root DNSKEY did not validate, for example because
the clock was wrong after a reboot, turning the option on would make every
lookup return `SERVFAIL`. With it off, Unbound keeps resolving without
validation. In normal operation, validation still works: a signed answer had the AD bit set on 2026-12-08,
and the query log marked 7,951 answers as secure in the 23.5 hours before the
2026-12-09 review. None of the Dnsmasq-forwarded zones had a DS record, so the setting
does not affect them.
[Unbound statistics review](../network/unbound-stats-2026-12-09.md#harden-dnssec-stripped-no-keep-it-off).

### Applying Unbound changes

Checked read-only on 2026-12-09 on OPNsense `26.7.10p2` with Unbound `1.26.2`:

- **Python is always in the module chain.** In
  `/usr/local/etc/inc/plugins.inc.d/unbound.inc`, `unbound_generate_config()`
  sets `$module_config = 'python '` without a condition. The generated
  `unbound.conf` loads `python-script: unbound-dnsbl/dnsbl_module.py`, which
  is a relative path inside the chroot. The DNSBL list was empty
  (`dnsbl.json` was 0 bytes).
- **The statistics switch covers only the logger.** The **Enabled** switch in
  the settings form on the Unbound overview reporting page (`general.stats`,
  `/ui/unbound/overview`) creates or removes
  `/var/unbound/data/stats`. `start.sh` starts `logger.py`, which writes
  `unbound.duckdb`, only when that file exists. Turning off statistics does not
  remove the Python module.
- **Native generation replaces the module files.** Before rendering
  templates, `unbound_generate_config()` deletes the `.py` files under
  `/var/unbound/unbound-dnsbl/` and copies them again from
  `/usr/local/opnsense/scripts/unbound-dnsbl/`. A test copy with the same PHP
  `copy()` call produced a root-owned `0644` file, which the `unbound` user can
  read.
- **Template output does not reach the running chroot by itself.**
  `dot.conf`, `access_lists.conf`, `domainoverrides.conf`, and
  `safesearch.conf` render to `/usr/local/etc/unbound.opnsense.d/`. Only
  `start.sh` copies them into `/var/unbound/etc/`. A reload does not apply
  forwarding-zone or access-list changes.
- **The native restart keeps the cache.** `configctl unbound restart` and the
  GUI **Apply** button run `unbound_service_stop()` and then `start.sh`. With
  `cacheflush=0`, the stop step dumps the cache to
  `/var/unbound/cache.dump.gz` and `start.sh` reloads it. OPNsense does not
  use `unbound-control reload`.

Evidence from the two manual reloads:

| Date (UTC) | Before the reload | Result |
| --- | --- | --- |
| 2026-10-24, about 13:49 | `configctl template reload OPNsense/Unbound/core` only | `reload_keep_cache` succeeded and kept the PID |
| 2026-12-08 20:29:20 | Native generation at 20:28:43 and 20:29:20, including the module redeploy | `pythonmod: can't open file unbound-dnsbl/dnsbl_module.py for reading`, followed by `fatal error: failed to init modules`. Unbound stopped until `configctl unbound restart` at 20:30:00. |

In the configd log, the second template generation and the reload both
happened at 20:29:20. A reload that overlapped the delete-and-copy window
would explain the missing file. This cause has not been confirmed, because
reproducing it would interrupt DNS. The operating rule does not depend on it:

```sh
# Apply approved Unbound changes (keeps the cache while cacheflush=0)
/usr/local/sbin/configctl unbound check
/usr/local/sbin/configctl unbound restart
```

Do not use `unbound-control reload`, `unbound-control reload_keep_cache`, or
`service unbound reload` on this router. During the short restart, AdGuardHome
keeps answering from its optimistic cache. On 2026-12-09, Unbound itself
answered only about 1.7% of its queries from cache, because AdGuardHome caches
in front of it.

On 2026-10-24, at the user's request, SERVFAIL and detailed DNSSEC validation
failure logging were enabled persistently through the native Unbound model.
The generated configuration passed validation and was applied with
`unbound-control reload_keep_cache`. A query to `dnssec-failed.org` verified
that validation failure reasons and the upstream address appeared in
`/var/log/resolver/latest.log`. Normal DNS and HTTPS checks remained successful.
Backup, verification evidence, log-reading commands, and targeted reversal are
recorded in [riverlight DNS investigation](../network/riverlight-dns-investigation-2026-10-24.md#failure-logging-enabled-after-investigation).

## DHCPv4 LAN

LAN DHCPv4 is enabled and served by Dnsmasq. ISC DHCPv4 is disabled for LAN.
The `os-isc-dhcp` plugin and `isc-dhcp44-server` package are no longer
installed; rollback to ISC requires reinstalling the plugin first.

```text
range: 192.168.1.10 - 192.168.1.250
gateway: 192.168.1.1
DNS server: 192.168.1.1
static reservations: 20
```

Static DHCPv4 reservations, with MAC addresses omitted:

```text
Sony-Kitchen          192.168.1.53
ng-groundfloor        192.168.1.101
ng-2ndfloor           192.168.1.102
ng-1stfloor           192.168.1.105
Sony-Livingroom       192.168.1.113
Xiaoyus-MBP           192.168.1.115
wiz_7d40b4            192.168.1.119
Canonedeb17           192.168.1.121
XiaoyuHsiPhone2       192.168.1.133
GS015852              192.168.1.156
docker-dev            192.168.1.176
cryptad-codex-lxc     192.168.1.180
zai-ie                192.168.1.181
hp-pve                192.168.1.200
ShellyPlusPlugUK-1    192.168.1.220
SELPHY                192.168.1.247
EAX12-charles         192.168.1.251
EAX12-2ndfloor        192.168.1.252
EAX12-kitchen         192.168.1.253
EAX12-hall            192.168.1.254
```

## DHCPv6 And Router Advertisements

LAN DHCPv6 is enabled and served by Dnsmasq. Router Advertisements remain served
by `radvd`, not Dnsmasq.

```text
range: fde1:c8ad:df47:4fa0::1000 - fde1:c8ad:df47:4fa0::1fff
DNS server: fde1:c8ad:df47:4fa0::1
static reservations: 2
Dnsmasq RA: disabled
```

Static DHCPv6 reservations, with DUID values omitted:

```text
Xiaoyus-MBP  fde1:c8ad:df47:4fa0::1e35
[unnamed]    fde1:c8ad:df47:4fa0::1d7d
```

Generated Router Advertisement state:

```text
interface: igc1
mode: assist
prefix: fde1:c8ad:df47:4fa0::/64
AdvManagedFlag: on
AdvOtherConfigFlag: on
AdvAutonomous: on
DeprecatePrefix: off
RDNSS: fde1:c8ad:df47:4fa0::1
DNSSL: localdomain
```

Manage Router Advertisements through OPNsense plugin commands, not raw
`service radvd restart`. See the IPv6 document for the reason and the exact
safe commands.

Post-migration service validation:

```text
dnsmasq is running as pid 60329
unbound is running as pid 60082
radvd is running as pid 83947
dhcp-host entries generated by Dnsmasq: 22
dhcp-range entries generated by Dnsmasq: 2
LAN-tagged dhcp-option entries generated by Dnsmasq: 3
Dnsmasq enable-ra entries: 0
```

DNS validation after migration:

```text
Dnsmasq 127.0.0.1:53053 resolves Xiaoyus-MBP.localdomain A -> 192.168.1.115
Unbound 127.0.0.1:5353 resolves Xiaoyus-MBP.localdomain A -> 192.168.1.115
AdGuardHome 127.0.0.1:53 resolves Xiaoyus-MBP.localdomain A -> 192.168.1.115
Unknown localdomain names return NXDOMAIN locally.
```

Immediately after cutover, `Xiaoyus-MBP.localdomain` AAAA did not resolve
through Dnsmasq because the client had not yet renewed a DHCPv6 lease from
Dnsmasq. Recheck DHCPv6 dynamic DNS registration after clients renew or
reconnect.

## Aliases

Current configured firewall aliases:

```text
warp_hosts (host):
  192.168.1.115
  192.168.1.208
  192.168.1.218
  192.168.1.239
  fde1:c8ad:df47:4fa0::14af
  fde1:c8ad:df47:4fa0::169f
  fde1:c8ad:df47:4fa0::1b52
  fde1:c8ad:df47:4fa0::1e35
  fde1:c8ad:df47:4fa0:14da:ddcf:eb93:3105

Local_Networks (network):
  192.168.0.0/16
  10.0.0.0/8
  172.16.0.0/12
  __lan_network
  2606:4700:110:89ed::/64
  2a02:8084:2001:6620::/64
  fde1:c8ad:df47:4fa0::/64
  2a02:8084:2001:6610::/64

Netflix (network):
  52.0.131.132
  3.221.228.214
  18.207.84.236
  54.204.25.0/28
  23.23.189.144/28
  34.195.253.0/25

warp_disabled (network):
  Local_Networks
  Netflix
  Perplexity
  ChatGPT_WARP_DISABLED
  46.62.154.231
  BACKBLAZE_NETWORKS
  2a01:4f9:c013:a7ce::1

BACKBLAZE_NETWORKS (network):
  206.190.208.0/21
  104.153.232.0/21
  149.137.128.0/20
  45.11.36.0/22
  2605:72c0::/32

ChatGPT_WARP_DISABLED (external):
  expire: 86400
  populated by Dnsmasq managed alias/ipset for:
    chatgpt.com
    cdn.auth0.com
    gstatic.com
    images.openai.com
    taobao.com (root domain and all subdomains)
    tournamentsoftware.com (root domain and all subdomains)
    telegram.org (root domain and all subdomains, including api.telegram.org)
    t.me (root domain and all subdomains)
    telegram.me (root domain and all subdomains)
    telegra.ph (root domain and all subdomains)
    YouTube domains listed in YouTube Direct WAN Routing

Perplexity (host):
  23.22.208.105
  54.90.207.250
  54.242.1.13
  18.208.251.246
  34.230.5.59
  18.207.114.171
  54.221.7.250
  104.22.20.156
  104.22.21.156
  172.67.40.29
  2606:4700:10::ac43:281d
  2606:4700:10::6816:159c
  2606:4700:10::6816:149c

ratelimit_clients (external):
  no inline content in config.xml

ADGUARD_HTTPS_V4 (host):
  94.140.14.15
  94.140.14.16
  94.140.15.16

ADGUARD_HTTPS_V6 (host):
  2a10:50c0::bad1:ff
  2a10:50c0::bad2:ff

NAT66_LAN_V6 (network):
  fde1:c8ad:df47:4fa0::/64
  2a02:8084:2001:6610::/64
```

Notes:

- `2a02:8084:2001:6610::/64` remains in `NAT66_LAN_V6` as a transitional old
  LAN prefix.
- `2a02:8084:2001:6620::/64` remains in `Local_Networks` and should be cleaned
  only after confirming no dependency remains.
- `2606:4700:110:89ed::/64` is currently part of `Local_Networks`; verify its
  dependency before removing or changing it.

## Firewall Policy

The explicit filter rules are now managed under `Firewall -> Rules [new]`.
Important explicit rules, in effective PF order after the migration:

```text
Rules [new] global/floating:
  pass out IPv4 from WAN_WARP address via WARP gateway
  pass out IPv6 from WAN_WARP address via WARP_IPV6 gateway
  pass logged IPv6 TCP/443 to ADGUARD_HTTPS_V6
  pass logged IPv4 TCP/443 to ADGUARD_HTTPS_V4

WAN:
  block logged direct WAN IPv6 TCP/443 to ADGUARD_HTTPS_V6
  block logged direct WAN IPv4 TCP/443 to ADGUARD_HTTPS_V4
  pass out IPv4 UDP/53 from WAN address (max 1024 states, Disable reply-to)
  pass inbound IPv6 UDP/41641 to WAN address for Tailscale direct connectivity

LAN:
  pass warp_hosts to ChatGPT_WARP_DISABLED without WARP IPv4 gateway
  pass warp_hosts to ChatGPT_WARP_DISABLED without WARP IPv6 gateway
  pass warp_hosts to BACKBLAZE_NETWORKS without WARP IPv4 gateway (sequence 67)
  pass warp_hosts to BACKBLAZE_NETWORKS without WARP IPv6 gateway (sequence 68)
  pass warp_hosts to !warp_disabled via WARP IPv4 gateway
  pass warp_hosts UDP/443 to !warp_disabled via WARP IPv4 gateway
  pass warp_hosts UDP/80 to !warp_disabled via WARP IPv4 gateway
  pass warp_hosts to !warp_disabled via WARP IPv6 gateway
  pass warp_hosts UDP/80 to !warp_disabled via WARP IPv6 gateway
  pass warp_hosts UDP/443 to !warp_disabled via WARP IPv6 gateway
  pass NAT66_LAN_V6 to !Local_Networks
  reject logged non-WARP LAN IPv6 internet traffic
  pass LAN TCP with configured connection limits
  pass default LAN IPv4 to any
  pass default LAN IPv6 to any

TAILSCALE:
  pass IPv4 from 100.64.0.0/10
  pass IPv6 from fd7a:115c:a1e0::/48
```

Operationally important ordering:

- The outbound WAN UDP/53 rule has **Disable reply-to** enabled. This
  allows answers to router-originated queries to reach the local resolver.
  [WAN DNS reply-loop repair](../network/wan-udp-dns-reply-loop-2026-11-23.md#repair-applied-on-2026-12-08).
- WARP policy-routing rules are before the general LAN NAT66 pass rule.
- The LAN NAT66 pass rule is before
  `Reject non-WARP LAN IPv6 internet (upstream PD not routed)`.
- The default LAN IPv6 allow rule exists, but it is later than the explicit
  WARP/NAT66/reject rules and should not be treated as the primary IPv6 egress
  control.

## NAT And Port Forwarding

Outbound NAT mode:

```text
hybrid
```

Explicit outbound NAT rules:

```text
WARP IPv4:
  interface: WAN_WARP / wg1
  source: warp_hosts
  destination: any

WARP IPv6:
  interface: WAN_WARP / wg1
  source: warp_hosts
  destination: any

Tailscale exit-node IPv4:
  interface: WAN / igc0
  source: 100.64.0.0/10
  destination: any
  description: Codex: Tailscale exit node IPv4 outbound NAT

LAN NAT66:
  interface: WAN / igc0
  source: NAT66_LAN_V6
  destination: any
  description: NAT66 LAN IPv6 to WAN address
```

The loaded PF NAT table confirms:

```text
nat on wg1 inet from <warp_hosts> to any -> (wg1:0)
nat on wg1 inet6 from <warp_hosts> to any -> (wg1:0)
nat on igc0 inet from 100.64.0.0/10 to any -> (igc0:0)
nat on igc0 inet6 from <NAT66_LAN_V6> to any -> (igc0:0)
```

Explicit port forward:

```text
protocol: UDP
external port: 43133
target: 192.168.1.115:43133
configured interfaces: wan, opt2, wireguard
```

PF also generated NAT reflection / hairpin helper rules for the UDP/43133
forward across several local interfaces.

## Static Routes

Current static host routes:

```text
94.140.14.15/32       via WARP       AGH Family v4 via WARP
94.140.14.16/32       via WARP       AGH Family v4 via WARP
94.140.15.16/32       via WARP       AGH Family v4 via WARP
2a10:50c0::bad1:ff/128 via WARP_IPV6 AGH Family v6 via WARP
2a10:50c0::bad2:ff/128 via WARP_IPV6 AGH Family v6 via WARP
```

These routes correspond to the AdGuard Family HTTPS aliases and firewall rules.

## WireGuard WARP

WireGuard is enabled for the WARP tunnel. Private keys and peer keys are not
documented here.

```text
instance name: Wrap
interface: wg1 / WAN_WARP
listen port: 51820
MTU: 1280
tunnel addresses:
  172.16.0.2/32
  2606:4700:110:8e08:fe8:72eb:5c58:1336/127
gateway: 172.16.0.1
routes disabled by instance: yes
configured DNS:
  1.1.1.1
  1.0.0.1
  2606:4700:4700::1111
  2606:4700:4700::1001

peer endpoint:
  162.159.192.1:2408
allowed tunnel address:
  0.0.0.0/0
  ::/0
keepalive: 25
```

WARP egress is controlled by firewall policy-routing rules and outbound NAT,
not by installing default routes from the WireGuard instance.

## Tailscale

Tailscale is enabled.

```text
listen port: 41641
accept DNS from tailnet: no
advertise exit node: yes
accept subnet routes: no
Tailscale SSH: disabled
disable SNAT: no
stateful filtering: disabled
advertised routes observed 2026-07-04:
  0.0.0.0/0
  ::/0
  192.168.1.0/24
  fd7a:115c:a1e0:b1a:0:7:c0a8:100/120
```

The `fd7a:115c:a1e0:b1a:0:7:c0a8:100/120` route is the Tailscale 4via6
representation of the LAN `192.168.1.0/24` subnet through this subnet router.
MagicDNS names such as `192-168-1-181-via-7` use this path and hairpin through
OPNsense even when the client is already on the LAN.

Runtime listeners:

```text
tailscaled UDP/41641 on IPv4 and IPv6
```

Firewall/NAT support:

- Tailscale tailnet IPv4 `100.64.0.0/10` is allowed inbound on `tailscale0`.
- Tailscale tailnet IPv6 `fd7a:115c:a1e0::/48` is allowed inbound on
  `tailscale0`.
- WAN allows IPv6 UDP/41641 to the WAN address for direct Tailscale connectivity.
- Outbound NAT translates Tailscale exit-node IPv4 traffic from
  `100.64.0.0/10` to the WAN address.

### Tailnet access policy (2026-12-08)

`jia-iphone-duo` can initiate Tailscale connections only to the `immich` node.
Its grant covers both Tailscale address families and all ports on that node.
The three grants for peer, subnet, and exit-node access use
`ipset:home-admin-devices` as their source. It contains the IPv4 and IPv6
addresses of the six devices that retain those permissions. Update the set
when adding an administrator device or when one of those addresses changes.

Tailscale accepted the policy after running 14 tests with 68 assertions. The
tests cover Immich access, denial of other peers and representative subnet and
exit-node destinations from the restricted iPhone, and continued access for
the six administrator devices. These checks evaluate the tailnet policy.
Direct connections over the local Wi-Fi follow the LAN rules.

## AdGuardHome, Unbound, And Family Routes

AdGuardHome is enabled and is the observed listener on port 53. Unbound is
enabled on port 5353 and has DNSSEC enabled. Dnsmasq listens on port 53053 as a
local connector for DHCP-registered names and reverse zones; clients still use
OPNsense on port 53. For the WARP exclusions managed by DNS, AdGuardHome
forwards to Unbound, Unbound forwards the managed
domains to Dnsmasq, and Dnsmasq populates the legacy-named
`ChatGPT_WARP_DISABLED` external alias while using explicit Cloudflare
upstreams from the managed include file.

Static routes force AdGuard Family HTTPS destinations through WARP/WARP_IPV6.
Floating firewall rules also pass those HTTPS destinations and block direct WAN
HTTPS to the same destinations.

This is a deliberate policy configuration. Do not remove the routes or aliases
without checking why AdGuard Family traffic was being forced through WARP.

## Zenarmor, Netflow, And Traffic Shaping

Zenarmor:

```text
enabled: yes
observed processes: eastpect, ipdrstreamer
cron job: Zenarmor periodicals, every minute
related sysctls:
  dev.netmap.buf_num=1000000
  dev.netmap.ring_num=1024
  dev.netmap.admode=2
```

Zenarmor license, account, database, and support fields were intentionally not
documented.

Netflow:

```text
collector enabled: yes
capture interfaces: wan
egress-only: wan
version: v9
target: 127.0.0.1:2056
active timeout: 1800
inactive timeout: 15
```

Traffic Shaper:

```text
pipe 10000:
  enabled: yes
  bandwidth: 10 Mbit
  mask: dst-ip
  description: PipeDown

pipe 10001:
  enabled: yes
  bandwidth: 80 Mbit
  mask: dst-ip
  description: PipeDown-CharlesPC-80Mbps

pipe 10002:
  enabled: yes
  bandwidth: 45 Mbit/s
  mask: none
  scheduler: WF2Q+
  description: WAN upload 45Mbps WF2Q+

queue 20002:
  enabled: yes
  pipe: 10002
  weight: 50
  mask: none
  AQM: CoDel target 5 ms, interval 100 ms, ECN
  description: WAN default CoDel class

queue 20003: pipe 10002, weight 100, CoDel 5/100 ms ECN, WAN FRP CoDel class
queue 20004: pipe 10002, weight 20, CoDel 5/100 ms ECN, WAN Backblaze CoDel class
```

The three historical Traffic Shaper rules remain disabled:

```text
sequence 1: disabled, LAN IPv6 destination 2606:4700:110:89ed::1b52 -> PipeDown
sequence 2: disabled, WAN IPv4 destination 192.168.1.208 -> PipeDown
sequence 3: disabled, WAN IPv4 destination 192.168.1.29 -> PipeDown-CharlesPC-80Mbps
```

Five production WAN-out rules are active:

```text
sequence 10: IPv4 TCP, destination 46.62.154.231 port 7000 -> queue 20003
sequence 20: IPv4, destination Backblaze four IPv4 networks -> queue 20004
sequence 30: IPv6, destination 2605:72c0::/32 -> queue 20004
sequence 40: IPv4 any -> any -> queue 20002
sequence 50: IPv6 any -> any -> queue 20002
```

Runtime confirms pipe `10002`, all three queues, five rules, 45 Mbit/s, WF2Q+,
weights and CoDel/ECN. Do not enable, remove, or repurpose the old
`10000/10001` objects as part of Storj tuning.

## Management Plane

Web UI:

```text
protocol: HTTPS
configured port: default
alternate hostname: 192-168-1-1-via-7
observed lighttpd listeners: TCP/80 and TCP/443 on IPv4 and IPv6
```

SSH:

```text
enabled: yes
port: 22
group: admins
root login: permitted
password authentication: enabled
observed listeners: TCP/22 on IPv4 and IPv6
```

SSH root login and password authentication are security-sensitive. They are
recorded here as current state, not as a recommendation.

Installed plugin list from the firmware config:

```text
os-adguardhome-maxit
os-sensei
os-sensei-updater
os-sunnyvalley
os-theme-cicada
os-vnstat
```

`os-isc-dhcp` was uninstalled after Dnsmasq DHCP validation. The orphaned
`isc-dhcp44-server` package was also removed. The package removal left the
legacy `dhcpd` user/group present; they are not used by the current Dnsmasq
DHCP service.

## WAN Link Speed Watchdog Cron

The WAN link speed watchdog is installed and executable:

```text
/usr/local/sbin/wan-link-speed-watchdog
repository source: scripts/opnsense/wan-link-speed-watchdog
permissions: -rwxr-xr-x root wheel
sha256: 5c09cf0c9bdb24a5f64a0722e377c9180db46d1a872bca68debb09a0fa6f6b42
```

The cron.d entry is installed:

```text
/usr/local/etc/cron.d/wan-link-speed-watchdog
permissions: -rw-r--r-- root wheel
sha256: 492ea06f8019b861e2e7d60ee2e7bf71a4eeee74e9d4365c6f01e4bc9946ef51
schedule: every minute
```

Current constants:

```php
const LOG_TAG = 'wan-link-speed-watchdog';
const TARGET_INTERFACE = 'igc0';
const EXPECTED_MEDIA = '1000baseT <full-duplex>';
const NTFY_URL = 'http://192.168.1.182/opnsense-alerts';
const STATE_FILE = '/var/db/wan-link-speed-watchdog.state';
const TEST_STATE_FILE = '/tmp/wan-link-speed-watchdog.test.state';
const LOCK_FILE = '/var/run/wan-link-speed-watchdog.lock';
const REMINDER_SECONDS = 3600;
const NTFY_TIMEOUT_SECONDS = 8;
```

Current production state after cron verification on 2026-07-04:

```json
{
    "state": "ok",
    "status": "active",
    "media": "Ethernet autoselect (1000baseT <full-duplex>)",
    "source": "ifconfig",
    "updated_at": "2026-07-04T12:47:00+00:00",
    "last_notified": 0,
    "changed_at": "2026-07-04T12:40:51+00:00"
}
```

Validation sent `[TEST]` degraded, reminder, and restored notifications to
`http://192.168.1.182/opnsense-alerts`. A simulated link-down run only wrote a
log entry. cron was restarted with:

```sh
/usr/local/sbin/pluginctl -s cron restart
```

This watchdog is notification-only and independent of the modem watchdog. See:
[OPNsense WAN Link Speed Watchdog](opnsense-wan-link-speed-watchdog.md).

## Gateway ntfy Alert Syshook

The Gateway Monitor ntfy alert syshook is installed and executable:

```text
/usr/local/etc/rc.syshook.d/monitor/80-gateway-ntfy-alert
repository source: scripts/opnsense/gateway-ntfy-alert
permissions: -rwxr-xr-x root wheel
sha256: e6999a96599283b675392107b0577c90fa849baacfdcd84123aa77c87f95a799
```

Current constants:

```php
const LOG_TAG = 'gateway-ntfy-alert';
const NTFY_URL = 'http://192.168.1.182/opnsense-alerts';
const STATE_FILE = '/var/db/gateway-ntfy-alert.state';
const TEST_STATE_FILE = '/tmp/gateway-ntfy-alert.test.state';
const LOCK_FILE = '/var/run/gateway-ntfy-alert.lock';
const CONFIRM_DELAY_SECONDS = 10;
const NTFY_TIMEOUT_SECONDS = 8;
```

Validation on 2026-07-04 confirmed:

```text
ntfy health: {"healthy":true}
real dry-run:
  WAN_DHCP   state=up status=none translated=Online source=configctl
  WAN_DHCP6  state=up status=none translated=Online source=configctl
  WARP       state=up status=none translated=Online source=configctl
  WARP_IPV6  state=up status=none translated=Online source=configctl
production state file: not yet created during dry-run/test-mode validation
test notifications sent:
  [TEST] OPNsense gateway down
  [TEST] OPNsense gateway restored
loss state behavior: logged only, no ntfy notification
```

This syshook is notification-only and independent of the modem watchdog. See:
[OPNsense Gateway ntfy Alert](opnsense-gateway-ntfy-alert.md).

## Modem Watchdog

On 2026-11-23 the watchdog moved from a gateway-monitor syshook to a
root cron task that runs `/usr/local/sbin/modem-watchdog --live` every minute.
It requires three consecutive failed IPv4 WAN checks and can send up to two
timed power-cycle requests per outage, at least 15 minutes apart. Its
production state is `/var/db/modem-watchdog.json`. The original hooks are
archived outside the syshook directory. See the
[modem watchdog runbook](opnsense-shelly-modem-watchdog.md).

## Follow-Up Items

Configuration items worth revisiting before future cleanup:

1. `NAT66_LAN_V6` still includes transitional
   `2a02:8084:2001:6610::/64`.
2. `Local_Networks` still includes stale
   `2a02:8084:2001:6620::/64`.
3. `Local_Networks` includes `2606:4700:110:89ed::/64`; confirm its dependency
   before removing it.
4. WARP IPv6 ULA entries for devices other than `Xiaoyus-MBP` should be checked
   against actual online client addresses before assuming IPv6 WARP policy is
   complete.
5. After LAN clients renew leases from Dnsmasq, verify DHCPv4/v6 lease
   registration, especially DHCPv6 AAAA records for static reservations.
6. Keep the user-selected 45 Mbit/s WF2Q+ isolation topology and monitor class
   bps/backlog/drops plus IPv4 and WAN_DHCP6 loss/RTT. If native IPv6 loss or
   HTTPS timeout returns, keep the production alert active and record it; do not
   auto-reduce the cap or describe 45 Mbit/s as a proven safe ceiling.
7. SSH root login and password authentication are enabled; keep only if this is
   intentional for the local operational model.

## Related Documents

- [OPNsense IPv6 over DS-Lite with Connect Box](../network/ipv6-dslite-opnsense-connectbox.md)
- [OPNsense Gateway ntfy Alert](opnsense-gateway-ntfy-alert.md)
- [OPNsense WAN Link Speed Watchdog](opnsense-wan-link-speed-watchdog.md)
- [OPNsense + Shelly Modem Watchdog](opnsense-shelly-modem-watchdog.md)

## Telegram Direct WAN Routing (2026-11-13)

At the user's request, added `telegram.org`, `t.me`, `telegram.me`, and
`telegra.ph` to the existing Dnsmasq-managed `ChatGPT_WARP_DISABLED` external
alias. Each domain override covers the root and all subdomains, including
`api.telegram.org`, `core.telegram.org`, and `web.telegram.org`. Matching
Unbound forwarding zones use `127.0.0.1:53053`. The existing IPv4/IPv6 direct
LAN pass rules precede WARP policy routing; IPv6 uses the existing WAN NAT66.

Backup on the router:
`/conf/config.xml.pre-telegram-direct-20261113-102910`.
Dnsmasq and Unbound were restarted; XML, Dnsmasq syntax, and Unbound checks
passed. Refreshed nested aliases and verified these observed DNS destinations
in both `ChatGPT_WARP_DISABLED` and `warp_disabled`:

- `149.154.167.99` (Telegram website and related tested names)
- `149.154.166.110` (API)
- `149.154.164.13` (Telegraph)
- `2001:67c:4e8:f004::9` (Telegram IPv6)

Removed eight PF state entries matching only those destinations by precise
state ID, including an existing IPv6 WARP connection. Address-based state
kill attempts had returned zero and did not remove that connection.
Subsequent API HTTPS tests from the Mac succeeded over both IPv4 and IPv6
with HTTP 302 to `https://core.telegram.org/bots`. PF states confirmed WAN NAT
`192.168.0.150` and WAN NAT66 `2a02:8084:2001:6600:2f0:cbff:feef:e549`,
with no WARP-translated API state remaining at the final check.

This uses observed DNS answers, not TLS hostname inspection. Clients using
independent encrypted DNS, cached addresses that have not entered the table,
or Telegram native app connections to other hard-coded IPs are not guaranteed
to match this domain-based policy. Shared destination IPs also share routing.
No Telegram-wide IP ranges were added.

For targeted rollback, remove the four matching Dnsmasq domain overrides and
Unbound forwarding entries, restart those services, and expire/remove only
Telegram destination entries from the managed alias before refreshing nested
aliases. The full backup above is available but restoring it can overwrite
unrelated subsequent changes.

## YouTube Direct WAN Routing (2026-11-17)

The existing Dnsmasq-managed external alias `ChatGPT_WARP_DISABLED` now
learns A and AAAA answers for the following domains and their subdomains.
Matching Unbound forwarding zones use `127.0.0.1:53053`.

- `youtube.com` covers the main site, Music, Studio, and TV subdomains.
- `youtu.be`, `youtube-nocookie.com`, `youtubekids.com`, and
  `youtubeeducation.com` cover short links, embedded playback, Kids, and
  the Player for Education.
- `googlevideo.com` covers video delivery. `ytimg.com`, `yt3.ggpht.com`,
  and `yt3.googleusercontent.com` cover thumbnails, assets, and avatars.
- `youtubei.googleapis.com`, `youtube.googleapis.com`, and
  `youtubei-att.googleapis.com` cover YouTube-specific API endpoints.

The existing LAN pass rules send matching traffic from `warp_hosts` via WAN
IPv4 NAT and WAN IPv6 NAT66. The alias retains its 86400-second expiration.
Addresses shared by multiple services use the same PF routing decision.
The YouTube hostnames used by AdGuardHome's Restricted Mode also match the
`youtube.com` suffix. Clients using a separate DNS resolver can still use
WARP for destinations the router has yet to learn.

Validation on OPNsense 26.7.9_1 included Dnsmasq and Unbound configuration
checks and service restarts. A one-time seed added 19 addresses from
observed LAN DNS and Unbound answers during the transition. A subsequent
test resolved six new `googlevideo.com` addresses through port 53 on
OPNsense and found all six in `ChatGPT_WARP_DISABLED` and `warp_disabled`.

From a Mac in `warp_hosts`, the home page returned HTTP 200 over HTTP/3
and a public video returned a 64 KiB HTTP 206 response over HTTPS on
both IPv4 and IPv6. The requests used answers from the router's LAN DNS.
PF states confirmed WAN NAT and NAT66 for all four connections. Thumbnail
and API HTTPS connections also used WAN NAT and NAT66. The Cloudflare
trace control reported `warp=on` for both families.

For targeted rollback, remove these 12 Dnsmasq domain overrides and their
matching Unbound query forwarding entries. Restart both DNS services and
refresh aliases. Existing dynamic addresses age out within the configured
expiry window. The full pre-change configuration is available on the router
at `/conf/config.xml.pre-youtube-direct-20261117-201601`.
