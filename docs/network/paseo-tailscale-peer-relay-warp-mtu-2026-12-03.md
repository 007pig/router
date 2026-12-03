# Paseo over Tailscale Peer Relay and WARP MTU

Observed 2026-12-03 between 12:09 and 12:16 UTC.

An iPhone on 5G repeatedly went into Reconnecting with Paseo in the foreground.
The MacBook Pro's Paseo daemon accepted connections on `100.104.200.3:6767`.
It received the iPhone's hello, but the Mac kept retransmitting data on the
TCP connection before the session timed out.

## Path and evidence

Tailscale used the Hetzner Peer Relay at `[2a01:4f9:c013:a7ce::1]:40000`.
The OPNsense PF state for that UDP flow showed that the Mac's LAN IPv6
traffic was routed through WARP on `wg1`, which had an MTU of 1280.
`warp_disabled` matched the relay's IPv4 address `46.62.154.231` and did
not match the relay's IPv6 address.

| Test | Result |
| --- | --- |
| Small Tailscale tunnel probes to the iPhone during reconnects | 20 of 20 replied |
| IPv4 ICMP to the iPhone through the tailnet, with fragmentation disabled | 1120-byte payloads, 6 of 6 replied. 1160-byte payloads, 0 of 6 replied |
| IPv6 ICMP from the Mac to the relay through WARP | 1280-byte IP packets arrived at the relay. 1281-byte packets sent in the same test did not arrive |
| Tailscale DISCO through Peer Relay, alternating probe sizes | 1220-byte probes arrived at UDP port 40000 and all four got replies. 1250-byte probes did not arrive and both timed out |
| IPv6 ICMP from OPNsense's native WAN address to the same relay | 1500-byte IP packets arrived and got replies |

The relay's packet capture and the native-WAN control place the size limit
on the Mac-to-relay leg through WARP. Tailscale adds its own headers to the
inner packets, so an inner packet that fits the Mac's Tailscale interface can
exceed WARP's outer 1280-byte limit. The Paseo handshake can progress on
smaller packets while larger TCP segments get retransmitted without
acknowledgment.

## Repair and validation

At 12:18 UTC, the relay's IPv6 address `2a01:4f9:c013:a7ce::1` was added
to the existing `warp_disabled` destination alias as a single host
(`/128`). The pre-change backup is
`/conf/config.xml.pre-warp-hosts-20261203-121800`. The configuration passed
XML validation, the filter and aliases were reloaded, and the live table
matched the new address. Two old Mac-to-relay UDP states that still routed
through WARP were removed by state ID.

- Three 1500-byte IPv6 packets sent from the Mac to the relay's public IPv6
  address received replies.
- After renegotiation, Tailscale selected the same Peer Relay using
  `46.62.154.231:40000`. OPNsense showed that UDP flow on native WAN
  `igc0`. The 1250-byte Tailscale probes and all ICMP probes to the iPhone
  through the tailnet, including 1252-byte ICMP payloads, received replies.
- The iPhone user confirmed Paseo stayed connected in the foreground on 5G.
  The Mac observed the same TCP connection for at least 55 seconds after
  the 12:19:03 handshake, with no timeout during that interval.

- [Existing OPNsense IPv4 bypass and WARP routing](../operations/opnsense-current-non-default-config.md)
- [Tailscale TCP and MTU troubleshooting](https://tailscale.com/docs/reference/troubleshooting/network-configuration/tcp-connection-two-devices)
