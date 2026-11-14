# Full Wi-Fi bars, but my phone was quietly using cellular

**Symptom:** Wi-Fi felt bad all over the house. Speed tests on my phone showed uploads around 3 Mbps and latency near a full second, even standing next to the access point with full bars. It looked like a coverage problem.

---

## What was actually happening

The clue was where the traffic was going. My phone was connected to my Wi-Fi network and showing full signal, but its traffic was leaving over the cellular network, not my home ISP.

That changed the question. It wasn't "why is my Wi-Fi slow," it was "why does my phone refuse to use it." Phones do this on purpose: if a Wi-Fi network has no working internet, the phone stays associated but sends traffic over cellular. So "slow Wi-Fi around the house" was really indoor cellular reception.

## Finding the real cause

Wireless clients on that network belong on my client VLAN (VLAN 20). They were associating with the access point but not getting a working connection, which points below the firewall rules, at Layer 2.

I compared the two ends of the cable between the switch and the access point:

| | Access point | Switch port it plugs into |
|---|---|---|
| Client VLAN (20) | **tagged** on that SSID | **untagged**, PVID 20 |
| Default VLAN (1) | untagged (its own management traffic) | not a member |

The two ends disagreed. The access point tags that network's traffic with VLAN 20 and expects tagged frames back. The switch port was set up as a plain access port, so it stripped the tag on the way out. The access point received untagged frames, treated them as its own management traffic, and never handed them to the wireless clients. Clients could send but never got replies, so no DHCP lease and no internet.

## The fix

Make the switch port a trunk, the same way the firewall's uplink already is:

- VLAN 20 (clients) and VLAN 40 (IoT): **tagged** on the access point's port
- VLAN 1: **untagged**, and the port's PVID set back to 1, so the access point's own untagged management traffic has somewhere to go

After that, clients got leases straight away, and the speed test showed my home ISP.

## What I changed at the same time

While I was in the access point's settings I also:

- moved 2.4 GHz from channel 6 to 11 and 5 GHz from channel 149 to 36
- lowered transmit power on both radios (2.4 GHz kept lower than 5 GHz so clients prefer 5 GHz)
- turned band steering off

## Result

| | Before | After |
|---|---|---|
| Download | ~37 Mbps | 262 Mbps |
| Upload | ~3 Mbps | 220 Mbps |
| Idle latency | ~1,000 ms | 10 ms |
| Jitter | 14–93 ms | 3 ms |
| Packet loss | 6.76% | 0% |
| Provider shown | cellular carrier | home ISP |

## What I can't claim

The "before" numbers were mostly measured over cellular, so the table compares cellular to working Wi-Fi. The trunk fix is what restored the connection. I changed the radio settings in the same session, so I can't say how much they added on their own. To know, I'd have to put the old channels and power back and test again with the trunk fixed.

Latency under a heavy download is still about 260 ms. That's a queueing problem (bufferbloat), separate from this one, and it's on my list.

## Lessons

- **Check which network a speed test actually used.** A phone on Wi-Fi with no internet falls back to cellular without telling you.
- **Full bars only means the radio link is good.** It says nothing about whether traffic gets past the switch.
- **Both ends of a link have to agree on tagged or untagged, per VLAN.** An access point that maps SSIDs to VLANs needs a trunk port, not an access port. A mismatch doesn't log an error anywhere. Frames just disappear.
- **PVID matters for the traffic you forget about.** The access point's own management traffic is untagged, so the port's untagged VLAN decides where the device itself lives.
- **Change one thing at a time when you want to know what fixed it.** I didn't, and now I can't split the credit.
