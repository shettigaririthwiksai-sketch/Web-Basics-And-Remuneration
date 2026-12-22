# Web Basics & Enumeration

**Minor Project | UNLOX**

## Project overview
This repository documents an authorized, educational reconnaissance project covering web fundamentals, passive and active subdomain enumeration, and directory/content discovery.

> **Authorization and safety:** Perform active DNS or directory enumeration only against your own lab/domain or a target for which you have explicit written permission. Keep findings confidential. Do not test public systems without authorization.

## Objectives
- Understand HTTP/HTTPS, requests, responses, and DNS resolution.
- Compare passive and active reconnaissance.
- Perform authorized passive and active subdomain enumeration.
- Discover and document web directories/content in an authorized lab.
- Analyse the attack surface and document findings responsibly.

## Tools
Record only the tools actually used, including versions where possible:
- Browser Developer Tools (Network tab) and/or Burp Suite
- Subfinder (passive sources only for Task 2)
- crt.sh and search-engine queries
- Gobuster or ffuf (authorized lab only)
- `curl`, `dig` or `nslookup` (if used)
- Wayback Machine and `robots.txt`

## Repository structure
| Folder | Contents |
|---|---|
| `Task-1-Web-Fundamentals/` | HTTP request/response and DNS analysis |
| `Task-2-Passive-Enumeration/` | Passive subdomain sources and merged list |
| `Task-3-Active-Enumeration/` | Active DNS results, validation, comparison |
| `Task-4-Directory-Discovery/` | Active and passive content discovery |
| `Task-5-Final-Report/` | Consolidated reconnaissance report |
| `Screenshots/` | Evidence screenshots grouped by task |
| `docs/` | Project brief and supporting documents |

## Tasks and evidence
1. **Task 1 – Web Fundamentals:** Add the captured request/response, identify its components, explain DNS resolution, and document one observed redirect.
2. **Task 2 – Passive Subdomain Enumeration:** Record the authorized domain, each passive source, source-specific results, de-duplicated list, and confirmation that no direct requests were sent to the target.
3. **Task 3 – Active Subdomain Enumeration & Validation:** Record the authorized lab target, wordlist/tool configuration, discovered names, live-host validation, passive-vs-active comparison, and noise/detectability reflection.
4. **Task 4 – Directory/Content Discovery:** Record the authorized lab application, tool configuration, discovered paths/status codes, Wayback Machine results, `robots.txt` observations, and combined content map.
5. **Task 5 – Consolidated Report:** Summarize counts, noteworthy findings, HTTP/DNS relationship, prioritized next steps, and the most effective technique.

## How to use this repository
- Complete the task notes in each folder.
- Replace every `[TODO]` field with your actual observations.
- Add genuine screenshots to the matching `Screenshots/Task-*` folder.
- Link screenshots from the relevant task notes using relative paths.
- Do not claim a scan, result, or validation unless you actually performed it.
- Export the completed consolidated report as `Task-5-Final-Report/Final-Project-Report.pdf`.

## Submission checklist
- [ ] All five tasks documented
- [ ] Actual commands/configuration and observations included
- [ ] Screenshots added and referenced
- [ ] Passive and active results compared
- [ ] Scope and authorization stated
- [ ] Final PDF report added
- [ ] Repository checked for secrets, credentials, private data, and unauthorized target information

## Author
- **Name:** [TODO]
- **Roll number:** [TODO]
- **Branch / year:** [TODO]
- **Course / organization:** [TODO]
- **Submission date:** [TODO]
