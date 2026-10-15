# A new domain user couldn't log in, but my own account could

**Symptom:** I created a second Active Directory account for a family member and tried to log in with it on the domain-joined Fedora laptop. The login screen said "authentication failed" every time. My own account on the same laptop worked fine.

---

## What I checked first

The account itself. It was enabled, not locked, not expired, and I had set the password myself. I reset it once and was still refused, so the password wasn't the problem.

## What the logs said

The SSSD journal had one line that explained everything:

```
sudo journalctl -u sssd --since "15 min ago" --no-pager | tail -40
→ sssd_be[...]: Backend is offline
```

SSSD was running, but it could not reach the domain controller. When it is offline it falls back to cached logins. My account was cached from earlier. The new account had never logged in on that machine, so there was nothing cached and it was refused.

## Finding the real cause

```
ping -c 2 <domain controller FQDN>
→ Temporary failure in name resolution

resolvectl query google.com
→ works
```

Ordinary DNS worked. Only the internal domain name failed. `resolvectl status` showed why: the laptop had been handed the two Pi-hole servers by DHCP, and neither of them knows anything about the internal AD zone. The domain controller was not in the list at all.

## Fix

Told the Wi-Fi profile to ask the domain controller first and the Pi-hole second, ignore the DHCP-provided DNS, and search the internal domain:

```
nmcli connection modify <profile> ipv4.ignore-auto-dns yes
nmcli connection modify <profile> ipv4.dns "<dc ip> <backup dns ip>"
nmcli connection modify <profile> ipv4.dns-search "<internal domain>"
nmcli connection up <profile>
sudo systemctl restart sssd
```

After the restart the ping answered, SSSD came online, and the new account logged in.

## Lessons

- "Authentication failed" does not always mean authentication. Here it was name resolution, two layers below. Check the bottom layer first.
- A cached login can hide a broken domain connection. My own account kept working, which made the machine look healthy.
- Anything that has to find Active Directory needs a DNS server that knows the AD zone. A filtering resolver like Pi-hole doesn't unless it is told to forward that zone. The cleaner long-term fix is a conditional forward on the Pi-hole, so every client gets it for free.
