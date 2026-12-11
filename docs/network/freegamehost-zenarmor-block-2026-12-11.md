# freegamehost.xyz Minecraft server blocked by Zenarmor (2026-12-11)

## Symptom

On 2026-12-11, `Charles-PC` (`192.168.1.29`) could not join the Minecraft Java
server `the-survival.fgh.wtf`, which is hosted by FreeGameHost (Paper, node
EU2). On the LAN, `ping the-survival.fgh.wtf` did not resolve, so the problem
first looked like a DNS failure.

A Mac on a different network (`192.168.101.0/24`) could join. Its `ping`
appeared to resolve the name to `198.18.1.204`. That address is in
`198.18.0.0/15`, which a fake-IP DNS proxy on that network returns. It is not a
real DNS answer, so it does not show that the name has an A record.

## DNS findings (not the cause)

- `fgh.wtf` is delegated to `gordon.ns.cloudflare.com` and
  `vera.ns.cloudflare.com`.
- The authoritative servers return `NOERROR` with no data for A, AAAA, and
  CNAME on `the-survival.fgh.wtf`. A random name in the same zone returns
  `NXDOMAIN`, so the name exists but carries no address records.
- The only record found is
  `_minecraft._tcp.the-survival.fgh.wtf SRV 0 5 27963 eu2.freegamehost.xyz.`
- `eu2.freegamehost.xyz` resolves to `51.91.82.209` (no AAAA).

This is expected for an SRV-only name. `ping`, browsers, and `nslookup` cannot
get an address for it; only the Minecraft Java client follows the SRV record.
The SRV record resolved correctly through every LAN DNS path tested:

- `192.168.1.1` over UDP and TCP
- `fde1:c8ad:df47:4fa0::1`
- Tailscale `100.100.100.100` and `fd7a:115c:a1e0::53`
- a Java JNDI lookup, which is the mechanism the Minecraft client uses

A Minecraft status ping to `eu2.freegamehost.xyz:27963` returned Paper 26.2
(protocol 776) with 4 of 20 players online.

Bedrock clients do not use SRV records. They must connect to
`eu2.freegamehost.xyz` on the Bedrock (Geyser) port shown in the FreeGameHost
panel.

## Root cause: Zenarmor security category

Zenarmor classified `freegamehost.xyz` and all of its subdomains as
**Security Category → Malware/Virus** and rejected the connections. The
evidence comes from the Zenarmor Elasticsearch `alert` and `conn` indices on
OPNsense, queried read-only through `127.0.0.1:9200`.

| Time (UTC) | Source | Destination | Port | Rejects |
| --- | --- | --- | --- | --- |
| 12-04 20:44–20:46 | Charles-PC `192.168.1.29` | `eu2.freegamehost.xyz` | TCP 27963 | 13 |
| 12-05 09:59–10:13 | Charles-PC `192.168.1.29` | `eu2.freegamehost.xyz` | TCP 27963 | 33 |
| 12-06 18:44 | Charles-PC `192.168.1.29` | `eu2.freegamehost.xyz` | TCP 27963 | 5 |
| 12-11 18:28 | Charles-PC `192.168.1.29` | `freegamehost.xyz`, `de`/`eu3`/`us` nodes | 443/UDP, 8080 | 15 |
| 12-11 18:29–18:32 | Charles-PC (ULA IPv6) | `panel.freegamehost.xyz` | TCP6 443 | 88 |
| 12-11 18:38–18:39 | xiaoyus-mbp (ULA IPv6) | `freegamehost.xyz`, `www` | TCP6 80/443 | 14 |

`the-survival.fgh.wtf` itself never appeared in a block.

## Fix

At 18:39 UTC on 2026-12-11, the user added Zenarmor domain whitelist
exceptions. They are stored in
`/usr/local/zenarmor/userdefined/db/Exception/exceptions.db`:

```text
domain,panel.freegamehost.xyz,Whitelisted,1
domain,freegamehost.xyz,Whitelisted,1
```

Every connection after that was allowed:

- 18:39–18:42: xiaoyus-mbp reached `freegamehost.xyz` and
  `panel.freegamehost.xyz`.
- 18:46–18:47: xiaoyus-mbp reached `eu2.freegamehost.xyz:27963`.
- 18:54–18:55: Charles-PC reached `eu2.freegamehost.xyz:27963`, and the user
  confirmed that Charles-PC could join the server.

The `freegamehost.xyz` exception also covers the subdomains, so the separate
`panel.freegamehost.xyz` entry is redundant.

## Lessons

- If a game or service "does not resolve", check Zenarmor blocks before
  assuming DNS is at fault. A name that has only an SRV record looks
  unresolvable to `ping` even when it is working correctly.
- Zenarmor reporting data is in local Elasticsearch. A read-only search
  example:

```sh
curl -s -H 'Content-Type: application/json' \
  'http://127.0.0.1:9200/zenarmor_*_alert-*/_search' \
  -d '{"query":{"query_string":{"query":"*example.com*","fields":["dst_hostname"],"analyze_wildcard":true}}}'
```

Related:
[Charles-PC SSH and ping timeout](charles-pc-ssh-ping-2026-11-23.md),
[Zenarmor configuration](../operations/opnsense-current-non-default-config.md#zenarmor-netflow-and-traffic-shaping).
