<p align="center">
  <img src="assets/banner.svg" width="100%" alt="1mTojii - cybersecurity student, red and blue team, tool builder" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=18&pause=1200&color=FF2E88&center=true&vCenter=true&width=640&lines=%3E+establishing+connection...;%3E+access+granted.+welcome+to+the+lab;%3E+code.+break.+secure." alt="typing intro" />
</p>

<p align="center">
  <a href="https://profile.hackthebox.com/profile/019db5b5-b12f-71f4-b48a-43ac3edf2127"><img src="https://img.shields.io/badge/Hack_The_Box-0a0a12?style=for-the-badge&logo=hackthebox&logoColor=00f0ff" alt="Hack The Box" /></a>
  <img src="https://img.shields.io/badge/Kristiania-Cybersecurity-0a0a12?style=for-the-badge&labelColor=ff2e88&color=0a0a12" alt="Kristiania, Cybersecurity" />
  <img src="https://img.shields.io/badge/Security%2B-in_progress-0a0a12?style=for-the-badge&labelColor=00f0ff&color=0a0a12" alt="Security+ in progress" />
</p>

---

## `> whoami`

Third-year cybersecurity student at Kristiania University of Applied Sciences, and a student assistant there. I work on both sides: I build small attack tools to understand how attacks work, and defensive tools to understand how they get caught.

Everything I build gets tests, a README that explains how it works, and an honest status. If something is unfinished, it says so.

## `> ls ./operations`

**[BlueTeam-tools](https://github.com/1mTojii/BlueTeam-tools)** `PYTHON` `C` `JAVA`
My defensive toolkit. The main tool is **BruteSentry**, which reads an auth log, flags IPs that hammer logins inside a sliding time window, scores severity, and can export results or fire a webhook, with no external dependencies. Next to it: **SusStringFinder**, a C scanner for suspicious strings in malware and obfuscated scripts; **headercheck**, which audits a site's HTTP security headers; and my own vulnerability rulebook from CTFs. Tests run automatically on every push. While testing, I found that BruteSentry's lowest severity label made low alerts vanish from the summary. That is fixed and has a test now.

**[RedTeam-tools](https://github.com/1mTojii/RedTeam-tools)** `PYTHON` `JAVA`
My offensive toolkit. **lfihunter** is a path traversal (LFI) fuzzer that swaps a `FUZZ` marker for curated payloads and only reports a hit when the real file's signature shows up in the response. It ships with its own deliberately vulnerable test server. Against that server it flags 48 of 53 payloads, and against a safe server it gives 0 false positives.

**[Project-Viper](https://github.com/1mTojii/Project-Viper)** `KALI` `OLLAMA` · *early build*
A local pentest assistant on a hardened Kali install (LUKS, VPN), running entirely on my own hardware through Ollama. I moved the base model from WhiteRabbitNeo-7B to Dolphin3 after the first one kept ignoring instructions. Next step is feeding it my own notes and MITRE ATT&CK data.

**[Tojii's Lab](https://github.com/1mTojii/Tojii-s-Lab)** · *planning*
An isolated home lab to attack and defend my own machines, with logging so I can see my own attacks from the blue team side. Every test will become a write-up here.

**[Portfolio-for-HageSan](https://github.com/1mTojii/Portfolio-for-HageSan)** `HTML` `CSS` `JS` · *client work*
A portfolio site built for a client in plain HTML, CSS and JavaScript, with no frameworks.

> Spot something wrong, unlawful or badly coded? Open an issue and I'll fix it. Everything here is for learning, on systems I own or have permission to test.

## `> cat stack.txt`

```text
languages   Python · C · Java · HTML/CSS/JS
security    Kali Linux · LFI/path traversal · log analysis · HTTP header auditing
ops         Git · GitHub Actions · Ollama · LUKS · WireGuard VPN
```

## `> ./roadmap --next`

- [ ] CompTIA Security+
- [ ] Build Tojii's Lab and test my own tools against real attacks
- [ ] Hack The Box write-ups for retired machines
- [ ] Bug bounties

## `> cat education.log`

**Bachelor in Cybersecurity**, Kristiania University of Applied Sciences (third year, in progress)

<details>
<summary>Courses and results</summary>

### Year 1, semester 1

| Course | Code | Result |
|---|---|---|
| Creative Web Project | PRO105 | Passed |
| Introduction to programming | PGR102 | Passed |
| Databases | DB1102 | Passed |
| Digital Technologies | TK1104 | Passed |

### Year 1, semester 2

| Course | Code | Result |
|---|---|---|
| Ethics and community responsibility | ESB1100 | C |
| Ethics and community responsibility (retake) | ESB1100 | B |
| Information security | TK2100 | Passed |
| Object-oriented programming | PGR112 | Passed |

### Year 2, semester 1

| Course | Code | Result |
|---|---|---|
| Ethical Hacking | ETH2100 | A |
| Cyberdefence | CYB2100 | A |
| Cloud security (Skysikkerhet) | SKY2100 | C (update incoming) |

### Year 2, semester 2

| Course | Code | Result |
|---|---|---|
| IT project management | BU5300 | B |
| Programming in C for Linux | PG3401 | B |
| Algorithms and Data Structures | PG4200 | C (update incoming) |
| Algorithms and Data Structures (retake) | PG4200 | A |
| Python Programming | PGR107 | A |

### Year 3, semester 1

In progress.

The exam deliveries are school material, so they are not public.

</details>

## `> top --activity`

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=1mTojii&background=0A0A12&border=FF2E88&stroke=33364A&ring=FF2E88&fire=00F0FF&currStreakNum=F4F4FA&sideNums=F4F4FA&currStreakLabel=00F0FF&sideLabels=8A8FA3&dates=8A8FA3" alt="GitHub streak" />
</p>

<p align="center"><sub><code>// hack responsibly. stay curious.</code></sub></p>
