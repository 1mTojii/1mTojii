<p align="center">
  <img src="assets/banner.svg" width="100%" alt="1mTojii, cybersecurity student, red and blue team" />
</p>

<p align="center">
  <a href="https://profile.hackthebox.com/profile/019db5b5-b12f-71f4-b48a-43ac3edf2127"><img src="https://img.shields.io/badge/Hack_The_Box-0a0a12?style=for-the-badge&logo=hackthebox&logoColor=00f0ff" alt="Hack The Box" /></a>
  <img src="https://img.shields.io/badge/Kristiania-Cybersecurity-0a0a12?style=for-the-badge&labelColor=ff2e88&color=0a0a12" alt="Kristiania, Cybersecurity" />
  <img src="https://img.shields.io/badge/Security%2B-in_progress-0a0a12?style=for-the-badge&labelColor=00f0ff&color=0a0a12" alt="Security+ in progress" />
</p>

<p align="center">
  <img src="assets/terminal.svg" width="100%" alt="My terminal: whoami, BruteSentry catching two brute force attacks, lfihunter confirming 48 of 53 payloads with 0 false positives" />
</p>

## `> whoami`

I'm Tojii, a third year cybersecurity student at Kristiania and a student assistant there. I like both sides of the fight. I build attack tools so I understand how attacks really work, and then I build defensive tools to see how they get caught.

Everything I put here has tests, a README that explains how it works, and an honest status. If something is unfinished or broke along the way, I say so.

<p align="center">
  <img src="assets/reaper.svg" width="100%" alt="ASCII art: a fist opens, a grim reaper rises out of the palm, points at you and laughs while popups take over the screen" />
</p>

<p align="center">
  <img src="assets/scoreboard.svg" width="100%" alt="9 tools built, 48 of 53 LFI payloads confirmed, 0 false positives, A in Ethical Hacking and Cyberdefence" />
</p>

## `> ls ./operations`

<table>
<tr>
<td width="50%" valign="top">

### <img src="https://img.shields.io/badge/RED_TEAM-0a0a12?style=for-the-badge&labelColor=ff2e88&color=ff2e88" alt="Red team" />

**[RedTeam-tools](https://github.com/1mTojii/RedTeam-tools)**

**lfihunter** is my path traversal fuzzer. It swaps a `FUZZ` marker for curated payloads and only calls something a hit when the real file's signature shows up in the response. It comes with its own deliberately vulnerable server, where it flags 48 of 53 payloads. Against a safe server it flags nothing.

**vibecheck** scans a site I own for the classic vibecoded app mistakes: an exposed .git folder, secrets in the front end, weak JWT secrets, open CORS and more. It only reads, never attacks, and refuses to run until you confirm the target is yours.

**trashnmap** is a tiny TCP scanner in Java. Nmap does it better, but I wanted to know how scanning works under the hood.

`PYTHON` `JAVA` `CI ON EVERY PUSH`

</td>
<td width="50%" valign="top">

### <img src="https://img.shields.io/badge/BLUE_TEAM-0a0a12?style=for-the-badge&labelColor=00f0ff&color=00f0ff" alt="Blue team" />

**[BlueTeam-tools](https://github.com/1mTojii/BlueTeam-tools)**

**BruteSentry** reads an auth log, spots IPs hammering logins inside a sliding time window, scores how bad it is and can fire a webhook. No external dependencies.

**SusStringFinder** is a C scanner for strings that give malware and obfuscated scripts away. **headercheck** audits a site's HTTP security headers. And **Tojii's RuleBook** is my own vulnerability notes from CTFs.

**weblogwatch** reads a web server access log and shows who was attacking it, worst IP first. **iocx** pulls IPs, domains, hashes and CVEs out of a threat report and hands them back defanged. **persistcheck** is a read only audit of the places Linux malware hides to survive a reboot.

`PYTHON` `C` `JAVA` `CI ON EVERY PUSH`

</td>
</tr>
</table>

**[Project-Viper](https://github.com/1mTojii/Project-Viper)** &nbsp;`KALI` `OLLAMA` &nbsp;<sub>early build</sub><br/>
My own pentest assistant. It runs fully offline on a hardened Kali install with LUKS and a VPN, through Ollama on my own hardware. The first base model kept ignoring instructions and even made up tools that don't exist, so I moved it to Dolphin3. Next up is feeding it my own notes and MITRE ATT&CK.

**[Tojii's Lab](https://github.com/1mTojii/Tojii-s-Lab)** &nbsp;<sub>planning</sub><br/>
An isolated home lab where I attack my own machines and then watch it happen in the logs from the blue side. My red tools go in, my blue tools have to catch them, and every test becomes a write up.

**[Portfolio-for-HageSan](https://github.com/1mTojii/Portfolio-for-HageSan)** &nbsp;`HTML` `CSS` `JS` &nbsp;<sub>client work</sub><br/>
A portfolio site I built for a client in plain HTML, CSS and JavaScript. No frameworks.

## `> cat findings.log`

Some bugs I caught in my own stuff, because breaking your own tools is half the job.

```diff
- BruteSentry silently dropped its lowest alerts from the summary
+ the severity label didn't match what the summary counted. fixed, and a test guards it now

- two tools crashed on Windows when output was piped to a file
+ they printed characters the default Windows encoding can't write. they fall back to plain ASCII now

- Viper kept writing fake conversations with itself
+ the chat template had no proper stop tokens. fixed it in the Modelfile
```

## `> cat stack.txt`

<p align="left">
  <img src="https://skillicons.dev/icons?i=py,c,java,html,css,js,linux,bash,git,githubactions&theme=dark" alt="Python, C, Java, HTML, CSS, JavaScript, Linux, Bash, Git, GitHub Actions" />
</p>

```text
offense    LFI and path traversal · web app misconfig scanning · port scanning · Kali Linux
defense    log analysis · brute force detection · IOC extraction · Linux persistence hunting · HTTP header audits · malware string triage
ops        Git · GitHub Actions · Ollama · LUKS · WireGuard
```

## `> ./roadmap --next`

- [ ] CompTIA Security+
- [ ] Build Tojii's Lab and throw my own tools at it
- [ ] Hack The Box write ups for retired machines
- [ ] Bug bounties

## `> cat education.log`

**Bachelor in Cybersecurity** at Kristiania University of Applied Sciences, third year and going.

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
| Object oriented programming | PGR112 | Passed |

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
| Algorithms and Data Structures | PG4200 | C |
| Algorithms and Data Structures (retake) | PG4200 | A |
| Python Programming | PGR107 | A |

### Year 3, semester 1

In progress.

The exam deliveries are school material, so they stay private.

</details>

## `> top --activity`

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=1mTojii&background=0A0A12&border=FF2E88&stroke=33364A&ring=FF2E88&fire=00F0FF&currStreakNum=F4F4FA&sideNums=F4F4FA&currStreakLabel=00F0FF&sideLabels=8A8FA3&dates=8A8FA3" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=1mTojii&bg_color=0a0a12&color=8a8fa3&line=ff2e88&point=00f0ff&area=true&area_color=ff2e88&title_color=f4f4fa&hide_border=true&custom_title=commits%20over%20the%20last%20month" width="100%" alt="Commit activity graph" />
</p>

> Spot something wrong, unlawful or badly coded? Open an issue and I'll fix it. Everything here is for learning, on systems I own or have permission to test.

<p align="center"><sub><code>// hack responsibly. stay curious.</code></sub></p>
