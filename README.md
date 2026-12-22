# Hyeokgyu Kwon — English Portfolio

Middle school technology teacher in Seoul and former cybersecurity specialist on the Republic of Korea Air Force CERT. I work at the intersection of hands-on security practice and secondary-school computing education.

- **Now:** teaching technology and ICT at a public middle school in Seoul (since 2023, with a break for military service)
- **Before:** security monitoring and incident response at the ROK Air Force Cyber Operations Center (Dec 2023 – Sep 2025), working with SIEM, SOAR, NAC, and firewalls
- **Education:** B.Ed. in Technology Education with a double major in Computer Education, Korea National University of Education (2023)
- **Interests:** embedded and BLE security, reverse engineering, and how middle school students learn to reason about security

## Security projects

| Project | What it is |
|---|---|
| [abl100-reverse-engineering](https://github.com/gurrb20111111-crypto/abl100-reverse-engineering) | Reverse engineering a Casio ABL-100WE watch: BLE GATT reconnaissance, teardown, and identification of its BLE SoC as a Renesas DA14531, with a hypothesis log that tracks which assumptions the evidence overturned |
| [Data recovery write-up](data-recovery.md) | Recovering about 500 GB from a 2 TB external HDD that Windows showed as RAW: SMART-based diagnosis, read-only extraction with DMDE, and three wrong conclusions (mine, the AI's, and one we shared) that I caught and corrected |
| [pwn.seclab](https://claude.ai/artifact/PuRZs8qcw2cUQNY9wSJDR8) | A personal web app for studying binary exploitation by tracing stack operations at the assembly level (in Korean) |

## Tools I built for my school

These are in daily use at my school. Each README starts with an English summary.

| Project | What it is |
|---|---|
| [school-console](https://github.com/gurrb20111111-crypto/school-console) | A Windows desktop app that brings the national school administration systems into one window and keeps teachers' logged-in sessions alive through the Chrome DevTools Protocol |
| [classroom-call](https://github.com/gurrb20111111-crypto/classroom-call) | Sends a message from the staff room to one classroom's interactive whiteboard over the school LAN, falls back to an internet relay, and confirms delivery |

## Classroom security activities

| Project | What it is |
|---|---|
| [Cyber penetration training CTF](https://mellow-dango-069811.netlify.app) | A six-mission browser CTF I use in class: hidden text, Caesar cipher, client-side privilege escalation through the URL hash, and a hard-coded credential bypass. Runs with no installation (in Korean) |
| [Okjeong Island SOS](https://claude.ai/artifact/MB4fQ41tMXpbDXNpqgGVtd) | A 3D web quest game for the wind-power unit (in Korean) |

## A note on language and tools

Most of these materials were made for Korean students and colleagues, so the originals are in Korean; I keep them as they are because they are the actual records of the work. I design the tools and their features, and implement them with AI coding assistants. Analysis such as the BLE reverse engineering is my own hands-on work.
