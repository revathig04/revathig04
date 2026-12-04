# Revathi G · Cybersecurity Intern

<p align="center">
  <img src="./hero.svg?v=1" alt="Revathi G — Cybersecurity Intern" width="100%" />
</p>

<p align="center">
  <img src="./about-life.svg?v=1" alt="About Revathi and current interests" width="100%" />
</p>

<p align="center">
  <img src="./stack.svg?v=1" alt="Cybersecurity toolkit and skills" width="100%" />
</p>

<p align="center">
  <img src="./id-dashboard.svg?v=1" alt="Identity dashboard" width="100%" />
</p>

<p align="center">
  <img src="./connect.svg?v=1" alt="Connect with Revathi" width="100%" />
</p>

## About

I'm **Revathi G**, a Cybersecurity Intern based in **Chennai, India**, focused on web application penetration testing, vulnerability assessment, and network security. I enjoy learning through hands-on labs, analysing security behaviour, and documenting findings clearly.

- **GitHub:** [@revathig04](https://github.com/revathig04)
- **Email:** [revathig.career@gmail.com](mailto:revathig.career@gmail.com)
- **Focus:** Web Application VAPT · Network Security · Reconnaissance

## Skills

- Web Application Penetration Testing
- Vulnerability Assessment (VAPT)
- Network Security
- Passive & Active Reconnaissance
- Android APK Static Analysis
- Bash Scripting · Linux · Python
- Kali Linux · Nmap · Burp Suite · Wireshark
- OWASP Juice Shop · Metasploitable 2 · VirtualBox Lab Setup

## Selected Projects

| Project | What it covers | Repository |
|---|---|---|
| Mediroza Web Application Pentest | Hands-on web application security testing and evidence documentation | [View repository](https://github.com/revathig04/mediroza-web-application-pentest) |
| Wireshark SOC Labs | Packet inspection, protocol analysis, and traffic investigation exercises | [View repository](https://github.com/revathig04/Networkwalks-Wireshark-SOC-Labs) |
| Password Cracking Labs | Password security and cracking practice | [View repository](https://github.com/revathig04/Networkwalks-Password-Cracking) |
| Footprinting and Scanning | Reconnaissance and scanning fundamentals | [View repository](https://github.com/revathig04/Networkwalks-Footprinting-and-Scanning) |
| Foundations and Reconnaissance | Security foundations and reconnaissance exercises | [View repository](https://github.com/revathig04/ITSimplera-Foundations-and-Reconnaissance) |
| Cybersecurity Lab Setup | Kali Linux virtual lab environment setup and verification | [View repository](https://github.com/revathig04/Networkwalks-Cybersecurity-Lab-Setup) |

## 3D Contribution Skyline

This profile can use [`yoshi389111/github-profile-3d-contrib`](https://github.com/yoshi389111/github-profile-3d-contrib) to generate a 3D night-view contribution city daily.

Create `.github/workflows/profile-3d.yml` with the workflow below. The action writes SVG files into `profile-3d-contrib/`; commit the generated output to the default branch.

```yaml
name: GitHub Profile 3D Contribution

on:
  schedule:
    - cron: "17 0 * * *"
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
      - uses: yoshi389111/github-profile-3d-contrib@latest
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          USERNAME: ${{ github.repository_owner }}
      - name: Commit 3D contribution graph
        run: |
          git config user.name github-actions[bot]
          git config user.email 41898282+github-actions[bot]@users.noreply.github.com
          git add profile-3d-contrib/
          git diff --cached --quiet || git commit -m "Update 3D contribution graph"
          git push
```

After the first successful run, add the generated night-view SVG to this README, for example:

```html
<p align="center">
  <img src="./profile-3d-contrib/profile-night-view.svg?v=1" alt="3D contribution night view" width="100%" />
</p>
```

> **Animation and compatibility note:** These graphics use inline PNG artwork, embedded WOFF2 fonts, CSS, and SVG SMIL only—no JavaScript or remote assets. GitHub's README renderer may disable or limit some SVG animation features, and GitHub sanitizes SVGs; static artwork remains the fallback. The hero uses the supplied character artwork as a subtle animated visual because no video file was included. The dashboard leaves repository star counts blank rather than inventing live metrics. If you share a video and current repository star counts, those can be added later.

## Files

- `hero.svg` — animated profile introduction
- `about-life.svg` — about panel and rotating focus cards
- `stack.svg` — orbit illustration and skill groups
- `id-dashboard.svg` — profile ID and dashboard
- `connect.svg` — contact cards
