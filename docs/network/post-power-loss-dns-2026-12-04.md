# DNS recovery after power loss

Observed on 2026-12-04. Times are Europe/Dublin (UTC on this date). The Mac
stayed up while OPNsense rebooted. Live checks were read-only.

## DNS path on macOS

The Mac had Use Tailscale DNS and MagicDNS enabled. The Tailnet had no general
DNS resolver override. Tailscale's local DNS entry point is `100.100.100.100`
(`fd7a:115c:a1e0::53` over IPv6). For `www.google.com` it used the DNS servers
from the Mac's LAN configuration, OPNsense at `192.168.1.1` and
`fde1:c8ad:df47:4fa0::1`. AdGuardHome listened on port 53 and forwarded to
Unbound on port 5353. [Tailscale Quad100 documentation](https://tailscale.com/docs/reference/quad100).

## Failure and recovery

- **14:52:40** — OPNsense booted. Its WAN IPv4 monitor recovered from the
  post-boot loss alarm at 15:00:40. WARP IPv4 moved from down to loss at
  15:00:35 and was Online when checked at 15:08:49.
- **14:53:45–15:08:55** — Unbound logged 3,419 default-zone failures with
  `all the configured stub or forward servers failed`. One at **15:06:12**
  was for `www.google.com. A`, matching the user's **15:06:13** `nslookup` that
  got `SERVFAIL` at both Tailscale DNS addresses.
- **15:08–15:09** — Direct DNS queries through OPNsense and Tailscale returned
  `www.apple.com` records. The macOS system resolver still reported no record
  for that name while it resolved `example.com` and `www.cloudflare.com`.
  The reason for the brief difference in the Mac's system resolver was not
  established.
- **15:10:48** — The same Quad100 `nslookup` returned Google addresses. macOS
  `getaddrinfo` returned IPv4 and IPv6 addresses for both Google and Apple.
  HTTPS by hostname returned HTTP 302 for Google and HTTP 200 for Apple.

## Upstream evidence

Unbound forwarded the default zone to `1.1.1.1` via the direct WAN and
`1.0.0.1` via WARP. Its `infra-host-ttl` was 900 seconds. The failure duration
is consistent with Unbound's timeout backoff after both paths became
unusable. The infrastructure cache snapshot after recovery showed a 120,000 ms
RTO for `1.1.1.1` and a 59 ms RTO for `1.0.0.1`. Direct TCP DNS to `1.1.1.1`
and both UDP and TCP DNS to `1.0.0.1` succeeded. [Unbound timeout and server selection](https://unbound.docs.nlnetlabs.nl/en/latest/reference/history/info-timeout-server-selection.html).

Direct UDP DNS to `1.1.1.1` still timed out. A capture of 10 packets on `igc0`
showed the DNS answer coming in from the Connect Box and OPNsense sending it
back out to the Connect Box repeatedly. The test flow's PF state matched
`Codex WAN UDP/53 state cap` and carried `reply-to: 192.168.0.1@igc0`, the
same behavior documented in the November incident. Local DNS was working
through the WARP-routed forwarder at the end of the check. [November WAN DNS reply loop](wan-udp-dns-reply-loop-2026-11-23.md).
