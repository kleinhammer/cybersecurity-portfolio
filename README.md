# David Klein — Cybersecurity Portfolio

Security architect focused on Microsoft identity, enterprise PKI, and cloud security. CISSP Associate; GIAC GCFA, GCIA, GCIH, GSEC, GPYC, GISF, and GFACT. Finishing my B.S. in Applied Cybersecurity at the SANS Technology Institute (expected 12/2026).

[LinkedIn](https://www.linkedin.com/in/kleincyber/) · [Credly](https://www.credly.com/users/david-klein.c72f15a4) · [GitHub](https://github.com/kleinhammer)

---

## About Me

I started soldering breadboards and taking electronics apart when I was six, and I never lost the urge to understand how things work underneath. My path into security wasn't a straight line. I studied music education at Florida Atlantic University, then worked as a data engineer and later as a contract technician programming CNC machines and industrial oven controls. Every one of those jobs ran on systems somebody had to keep running and keep safe, and that is the part I kept drifting toward.

In 2021 I joined a managed service provider as a cyber security engineer. I handled incident response, penetration tests, and cloud migrations, and later ran the company's security program. In 2023 I helped build the IoT Village labs and CTF for DEF CON 31, which was my first time on the other side of a capture-the-flag. Today I design identity, PKI, and logging architecture for a regulated gaming and hospitality organization.

CTFs keep me honest. My day job leans toward architecture, and a timed competition forces me back into the hands-on fundamentals: reading packets, cracking hashes, and working through logs under a clock.

---

## National Cyber League — Fall 2026

The [National Cyber League](https://nationalcyberleague.org/) (NCL) is a seasonal CTF run on the Cyber Skyline platform. Challenges cover nine categories: Open Source Intelligence, Cryptography, Password Cracking, Log Analysis, Network Traffic Analysis, Forensics, Scanning & Reconnaissance, Web Application Exploitation, and Enumeration & Exploitation. Each category ramps from Easy to Hard.

I competed in all three Fall 2026 games, playing in the **Experienced Student Bracket** (players enrolled in advanced degrees or with extensive industry experience).

| Game | Dates | Result |
| --- | --- | --- |
| Practice Game | Fall 2026 | Warm-up; worked challenges in every category offered |
| Individual Game | 10/23/2026 – 10/25/2026 | **102nd of 407** (75th percentile) · 2,115 / 3,000 points · 82.8% completion |
| Team Game (SANS.edu 4) | 11/06/2026 – 11/08/2026 | **26th of 290** (92nd percentile) · 2,975 / 3,000 points · 96.0% accuracy · 99.4% completion |

### Score Reports

- **Individual Game Scouting Report:** [cyberskyline.com/report/JHT4C9C5D5R1](https://cyberskyline.com/report/JHT4C9C5D5R1) · [PDF copy](reports/NCL-Fall-2026-Individual-Game-Scouting-Report.pdf)
- **Team Game Scouting Report:** [cyberskyline.com/report/6J05X70589WC](https://cyberskyline.com/report/6J05X70589WC) · [PDF copy](reports/NCL-Fall-2026-Team-Game-Scouting-Report.pdf)

Cyber Skyline asks visitors for an email address before showing a report; the PDF copies open directly.

**Top categories**

| Individual Game | Team Game |
| --- | --- |
| Password Cracking — 95th percentile | Enumeration & Exploitation — 98th percentile |
| Open Source Intelligence — 79th percentile | Password Cracking — 98th percentile |
| Scanning & Reconnaissance — 76th percentile | Web Application Exploitation — 98th percentile |

> NCL does not allow public write-ups of its challenges, so this page covers my approach, preparation, and lessons learned rather than specific solutions.

---

## Reflection

**Preparation paid off more than speed.** Before the season I built a personal, open-book reference vault in plain Markdown, organized around the nine NCL categories. Each note leads with a command I can copy and paste. The vault also has a script that checks every command against my Kali VM before game day. During the Individual Game, I could find a technique in seconds instead of searching the web. The vault stays private, but building it was half the learning.

**Write it down as you go.** NCL challenge instances close once you complete them, and you can't get back into a game after it ends. I used the SANS CTF write-up template for every challenge I touched and wrote more than 80 private write-ups across the three games. That habit turned a weekend of competition into notes I'll actually reuse.

**Knowing when to stop is a skill.** Password Cracking was my strongest category: 95th percentile with 95% accuracy in the Individual Game, and a perfect score in the Team Game. I also completed every Log Analysis question in the Individual Game. The hardest lesson came on a Hard cracking challenge. I built custom wordlists and rules, tested them against the passwords I had already cracked, and still couldn't crack the rest. Proving that I had exhausted the keyspace, and moving on, was worth more than another hour of GPU time.

**Where I still have room to grow.** The Individual Game showed my gaps plainly. I didn't score in Web Application Exploitation, finished only half of Enumeration & Exploitation, and my Forensics accuracy was 46.7%, which means I was submitting answers before I had verified them. I also learned to read every challenge's rules carefully. Scope and allowed tooling change from challenge to challenge, and a live instance that locks on completion needs a plan before you start it.

**Playing on a team is different.** In the Team Game I focused on Password Cracking and Cryptography so my teammates could spread across the other categories. Splitting the work by strength and checking each other's answers before submitting took our accuracy to 96%, against a bracket average of 76.4%, and put us 26th of 290 teams.

---

## Highlights

- **Team Game:** 26th of 290 teams (92nd percentile), 2,975 of 3,000 points, and 96% accuracy, with three categories at the 98th percentile.
- **A personal playbook:** a Markdown/Obsidian reference vault built before the season, with command-first cheat sheets, a "first moves" checklist for each category, and an automated check of every command on Kali.
- **Disciplined documentation:** 80+ structured write-ups using the SANS CTF write-up template, kept private to follow NCL rules.
- **Methodical password cracking:** identified hash types, profiled the targets, built custom wordlists and rules, and tracked every attack tier so nothing was tried twice.
- **Individual Game:** 102nd of 407 experienced players (75th percentile), and 95th percentile in Password Cracking.

### Tools I relied on

`hashcat` · `John the Ripper` · `Wireshark` / `tshark` · `Zeek` logs · `jq` / `awk` / `grep` · `CyberChef` · `nmap` · `Burp Suite` · `YARA` · `exiftool` / `binwalk` · Python

---

## What's Next

- Publish write-ups from CTFs that allow public solutions, using the same template.
- Compete in the next NCL season and close my Individual Game gaps in Web Application Exploitation, Enumeration & Exploitation, and Forensics accuracy.
