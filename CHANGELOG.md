# Changelog

What changed in the lab, newest first. Dates are when the work was done where I know the day, otherwise when it was written up here. Every commit in this repo is also timestamped: the **History** button on any file shows exactly when each line changed.

---

## 2026-12-16
- **Built a second Proxmox node** from my old desktop instead of buying a mini PC: Ryzen 5 5500, 16 GB, RTX 3060, NVMe. Its job is heavy lifting (lab VMs, Immich, a second domain controller), not sitting idle as a spare.
- Added an Intel I210 network card for management and future cluster traffic, because that link is the one that must not drop. The onboard port is reserved for a VLAN trunk for VMs. Confirmed the card was a genuine Intel part from its PCI ID (8086:1533) before relying on it.
- BIOS for a headless server: hardware virtualization and IOMMU on, power back on after an outage, and no "press F1 to continue" stop at boot, since nobody will be there to press it.
- Installed Proxmox VE 9.3 from an ISO I checked against the published SHA-256 hash, with a static address on the management network. Swapped the enterprise repository (needs a paid subscription) for the no-subscription one and fully updated it.
- First boot had no network. `ip -br link` showed the Intel port up but NO-CARRIER: the cable was in the onboard port. Moved it and it came up. Checking the physical layer first saved a lot of guessing.
- Earlier this month: the old CPU came out of the socket with the cooler during a repaste and bent pins, so this build has a replacement CPU ([mistakes](docs/mistakes.md)).

## 2026-12-02
- **Found that NUT was never actually installed on the hypervisor**, even though this README said the UPS shut things down cleanly. Installed it, set shutdown at 50% battery or 5 minutes of runtime left, and made the hypervisor a NUT network server. The secondary node and the Pi are network clients, through a firewall rule that only opens the NUT port from the server VLAN to the hypervisor. The NAS is next.
- **Found the weekly Ansible patching had failed every run since October 11.** Switching SSH to key-only on October 6 broke the password login the patching job used, and nothing alerted on the failures. Fixed it with a dedicated Ed25519 key that only works from the automation server's address (`from=` in `authorized_keys`). Both patch jobs are green again and the secondary node caught up on about 40 updates. Still to add: an alert when the job doesn't report success.

## 2026-11-14
- Wrote up a Wi-Fi fix from October: wireless clients had full signal but no internet because the access point tagged its SSID with the client VLAN while its switch port was an untagged access port. The port is now a trunk. [Write-up](docs/06-wifi-full-bars-no-internet-vlan-trunk.md).
- Redrew the topology diagram to match the lab as it is now: Suricata on the firewall, the Termix SSH gateway, Cloudflare Access and the Workers AI alert pipeline, and Uptime Kuma shown on the edge Pi where it actually runs.
- README brought up to date: the local AI server is marked retired (see 2026-10-11), and the roadmap now lists the second node I'm planning for a Proxmox cluster.
- No new builds between mid-October and now. School came first for a few weeks.

## 2026-10-15
- Set up a second user on the domain-joined laptop: a regular AD account (no admin rights), a private personal folder on the NAS, and a separate disk-unlock passphrase in its own LUKS key slot so the primary passphrase never has to be shared. The new login failed at first because the laptop's DNS didn't know the internal domain; fixed by pointing the Wi-Fi profile at the domain controller first ([write-up](docs/05-new-domain-user-sssd-offline.md)).
- Looked into joining the NAS to the domain. Reports from other owners say the join fails against a domain at the newest functional level, so the NAS uses local accounts for now.
- Applied for a networking grant to fund exam vouchers and a second lab node.

## 2026-10-11
- Retired the local AI server four days after building it. On a real task the planning assistant looped instead of planning, and a general chatbot on a mid-size local model wasn't better than tools I already had. The AI that stays is the kind that works on the lab's own data: the alert helper and the daily Wazuh digest.

## 2026-10-10 (evening)
- Recovered the DNS/SIEM box after it booted without its USB backup drive and dropped into emergency mode. Added `nofail` to the drive's mount line so a missing drive can't block boot again ([write-up](docs/04-missing-mount-emergency-mode.md)).
- Cable cleanup in the rack: power and network separated, zip-tied loosely through the floor slots, nothing re-patched to a different switch port. Wrote a shutdown runbook of what can be unplugged and what needs a clean shutdown first.
- **Desktop SSH:** installed Windows OpenSSH Server, set it to start automatically, scoped the firewall rule to the private network, and logged in from the SSH gateway with a key. Password login is off. Found along the way that a Windows PIN is not an SSH password, and that administrator accounts read keys from a different file with strict permissions.
- Set the desktop's power profile for use as a local AI server: sleep after 2 hours idle, no hibernate, screen off after 10 minutes. Confirmed Open WebUI loads from a phone on the home network (plain HTTP on its own port).
- Added DHCP reservations in OPNsense for the services that matter (Pi, NAS, desktop, Open WebUI, Termix, monitoring, Immich host) so their addresses can't shift.

## 2026-10-10
- Added the four troubleshooting write-ups the README already linked to (`docs/`). They had never been uploaded, so those links were broken.
- Added this changelog and a "last updated" date to the README.
- Split the roadmap into "working on now" and "later". Dropped GNS3, which I no longer use.

## 2026-10-09
- Rack reorganized: patch panel and core switch moved up without unplugging anything, opening a gap for a 1U shelf and a small second server.
- Wrote up Suricata, the local AI server, the rescue-port laptop profile and recent fixes in the README.
- Planning assistant on the local AI server. Found that default document retrieval was dropping parts of the rubric, and fixed it with full-context mode.

## 2026-10-07
- **Suricata IDS** enabled on the firewall: IDS-only mode, three internal interfaces, about 61,000 Emerging Threats Open rules. Snapshot taken first, and the firewall VM raised to 8 GB of memory.
- **Local AI server** built: Ollama (Qwen3 14B) on the desktop GPU, Open WebUI in a container on the server VLAN, and a Windows Firewall rule that only lets that container reach the model.
- Fixed a Nextcloud 503 after an automatic update left the database un-upgraded (snapshot, then `occ upgrade`).
- Break-glass network profile on the laptop for the rescue port, tested.
- Learned not to shut down the firewall VM from a web UI that's reached through that same firewall.

## 2026-10-06
- **Cloudflare Access** in front of the one public service (Uptime Kuma). Fixed a tunnel 502 caused by a route still pointing at the Pi's pre-rebuild address.
- **AI alert helper**: Kuma alerts go to a Cloudflare Worker, Workers AI suggests a likely cause and first checks, and the result is posted to Discord.
- **AI Wazuh digest**: a daily script groups about 10,000 alerts by rule, and only those summaries go to the Worker for a plain-English verdict.
- **Termix** SSH/remote-desktop gateway, HTTPS and TOTP only.
- Fixed the Authentik outpost's own host setting, which was still on plain HTTP.
- SSH is key-only (Ed25519) on the Pi and the DNS/SIEM box.

## 2026-10-05
- Uptime Kuma alerts to Discord.
- **Automated patching**: Ansible through Semaphore, with weekly schedules for the Pi and the secondary resolver.
- Immich photo library moved onto the NAS, with a systemd mount dependency so Docker waits for the share.

## 2026-10-04
- Created this repo: README, topology diagram, Ansible update playbook.
- **Prometheus + Grafana** monitoring replaced Netdata, which had been driving the Pi's Docker daemon to about 118% CPU.
- Second managed switch joined to the core switch by an 802.1Q trunk.
- Wake-on-LAN for the desktop through the firewall.

## 2026-10-02
- Permanent rescue port on the core switch, on the hypervisor's Layer 2 segment.
- Locked myself out of the firewall with its own two-factor login and recovered (hypervisor CLI, rescue port, single-user mode).

---

## Before October 2026 (summary)
- Active Directory domain with AD-integrated DNS, four VLANs behind OPNsense, one-way IoT isolation.
- Second DNS resolver (Pi-hole + Unbound) on separate hardware ([write-up](docs/01-dns-silent-drop.md)).
- Fedora laptop joined to the domain, with full-disk encryption ([Kerberos write-up](docs/02-kerberos-clock-skew.md)).
- WireGuard replaced by Tailscale as subnet router and exit node ([write-up](docs/03-wireguard-to-tailscale.md)).
- Wazuh SIEM with agents on four endpoints.
- Authentik SSO with TOTP. Found and fixed providers sending logins over plain HTTP.
- Returned a NAS that no longer gets security updates. Replaced it with a hardened RAID 1 NAS with snapshots and a nightly off-box copy.
- Passed CompTIA A+.
