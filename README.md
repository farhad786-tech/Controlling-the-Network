# Network Pivoting & Lateral Movement — Hands-On Lab Portfolio

A hands-on project covering how attackers traverse a network after gaining initial
access: bug-bounty reconnaissance methodology, building a NAT pivot through a
dual-homed host, and the theory and detection of Kerberoasting. Hands-on work was
done in an isolated VirtualBox lab (Kali / Metasploitable / Ubuntu); the Active
Directory exercise is documented as theory because no domain controller was available.

> **Ethics & scope:** all work was performed in a self-contained lab for learning
> purposes only. Where an environment constraint prevented a live result (no AD
> domain), I documented the theory, the commands, and the defensive detection rather
> than overstating an outcome.

## Skills demonstrated
- **Network pivoting / NAT:** turning a dual-homed host into a router with Linux IP
  forwarding + `iptables` MASQUERADE/FORWARD rules, then proving reachability across
  segments
- **Linux networking:** interface configuration (`ifconfig`, `netplan`, `ip addr`),
  routing, ICMP verification, reading `iptables` counters to confirm traffic flow
- **Web app security methodology:** scoping a real bug-bounty program, API mapping via
  an intercepting proxy, and IDOR / account-takeover test planning across user roles
- **Active Directory attack theory:** Kerberoasting workflow (SPN ticket request →
  offline crack) and the detection/mitigation that defenders apply
- **Threat intelligence:** summarizing a malware technical report and tying it to
  lateral-movement concepts

## Tools & environment
Kali Linux · Metasploitable 2 · Ubuntu Server · VirtualBox (internal + host-only
networks) · `iptables` · Burp Suite · Windows 11 Pro client · `klist` / `setspn` /
`nltest`

## Repository contents
- `nat-pivot-commands.sh` — reproducible commands for the NAT pivot setup and tests.
- `Lab 7 - Controlling the Network.pdf` — full written report with methodology and analysis.
- Numbered `.png` files — terminal captures referenced below.

---

## 1. Bug-Bounty Reconnaissance & Test Planning (Web App Security)
**Goal:** scope a real program and plan impactful testing. Working from the DoorDash
program on HackerOne, I noted the program rules (no automated tooling, no service
impact, required `X-Bug-Bounty` header, impact-based rewards) and the three user roles
(consumer, dasher, merchant) across web and mobile.

My test plan: create accounts for each role, proxy traffic through Burp to map the API,
then probe where roles intersect — order history, address book, and payment/payout
settings — for **IDOR** (one user reaching another's data or money) and test login /
password-reset flows for **account takeover**. The objective is to determine what, if
any, information one user type can access about another.

## 2. NAT Pivot Through a Dual-Homed Host (Network Pivoting)
**Goal:** give a client on an isolated segment access to another network *through* a
pivot — the technique an attacker uses with a dual-homed foothold.

**Topology:** Metasploitable is dual-homed — `eth1` 10.0.0.1 on the internal VirtualBox
network and `eth0` 192.168.56.108 on the host-only network. The Ubuntu client sits on
the internal network only (`enp0s3` 10.0.0.15, gateway 10.0.0.1) with no route to
192.168.56.0/24.

I configured the pivot's internal interface, enabled IP forwarding, and added NAT rules
(`MASQUERADE` on egress + `FORWARD` accept rules for internal→external and established
return traffic). From the client I then reached a host on the far network, and the
`MASQUERADE` packet counter on the pivot confirmed traffic was being forwarded and
translated. Full commands are in `nat-pivot-commands.sh`.

![Pivot eth1 = 10.0.0.1](01-metasploitable-eth1-10.0.0.1.png)
![IP forwarding enabled](04-ip-forward-enabled.png)
![FORWARD rules](05-forward-rules.png)
![Client ping through the NAT pivot](07-ubuntu-ping-through-nat.png)

**Result:** IP forwarding moved packets to the pivot, the `MASQUERADE` rule rewrote the
source to a valid address on the far interface, and the `FORWARD` rules permitted the
traffic — giving the isolated client reachability it otherwise had no route for.

## 3. Threat-Intel Reading — Astaroth Spambot (Lateral Movement)
**Goal:** connect real-world malware tradecraft to the lab concepts. I summarized
CrowdStrike's report on a new spambot component of **Astaroth**, a banking trojan active
since 2015. After loaders drop it, it installs a browser-automation tool and reuses the
victim's browser profile to log into WhatsApp and spam their contacts. I chose it
because it illustrates abuse of existing sessions/credentials — conceptually adjacent to
pass-the-ticket / pass-the-hash lateral movement.

## 4. Kerberoasting — Theory & Detection (Active Directory)
**Goal:** understand Kerberoasting end to end. The attack requests a service account's
Kerberos service ticket from the domain controller and cracks it **offline**; because the
ticket is encrypted with the account's password, a weak password falls quickly, and
offline cracking neither alerts the owner nor locks the account.

The attack requires an Active Directory domain. My lab had only a standalone Windows 11
Pro client, so the steps correctly failed — no cached tickets (`klist`), LDAP/SPN query
fails with no domain (`setspn -Q */*`), and `nltest /dsgetdc:bank.local` returns
`ERROR_NO_SUCH_DOMAIN`. I documented this rather than faking a result.

![No domain — klist / setspn / nltest](08-kerberoast-no-domain.png)

**With a domain**, the flow would be: create a service account with a weak password →
`GetUserSPNs.py -request` to obtain the ticket hash → crack with `hashcat` mode 13100 and
a wordlist (e.g. `rockyou.txt`) → use the recovered credentials to move laterally.

**Detection & mitigation:** use long, random passwords for service accounts and Group
Managed Service Accounts; avoid RC4 where possible; and review **Event ID 4769** for
RC4-encrypted service-ticket requests (suggestive of, though not proof of, Kerberoasting).

---

## Summary
This project ties together how attackers move through a network after initial access:
reconnaissance and impact-focused web testing, a working NAT pivot across isolated
segments, malware tradecraft for lateral movement, and the theory plus **defensive
detection** of Kerberoasting. The emphasis throughout is on reproducible technique and
honest reporting — documenting constraints instead of overstating results.

*Additional captures (interface config, gateway ping, MASQUERADE test) are included as
numbered `.png` files. Full methodology is in the PDF report.*
