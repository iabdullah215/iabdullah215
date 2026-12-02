<a href="https://iabdullah.vercel.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Images/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="Images/header-light.svg">
    <img alt="Hwat.Sauce: Offensive Security, Red Team Operator, CTF Player, AppSec Engineer" src="Images/header-dark.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://iabdullah.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/portfolio-iabdullah.vercel.app-34d399?style=flat-square&labelColor=09090b"></a>
  <a href="https://iabdullah.vercel.app/blog"><img alt="Blog" src="https://img.shields.io/badge/blog-writeups-34d399?style=flat-square&labelColor=09090b"></a>
  <a href="https://iabdullah.vercel.app/contributions"><img alt="Contributions" src="https://img.shields.io/badge/research-CVEs_%26_advisories-34d399?style=flat-square&labelColor=09090b"></a>
  <a href="https://medium.com/@iabdullah_215"><img alt="Medium" src="https://img.shields.io/badge/medium-@iabdullah__215-e4e4e7?style=flat-square&logo=medium&logoColor=e4e4e7&labelColor=09090b"></a>
  <a href="https://twitter.com/iabdullah_215"><img alt="X" src="https://img.shields.io/badge/x-@iabdullah__215-e4e4e7?style=flat-square&logo=x&logoColor=e4e4e7&labelColor=09090b"></a>
  <a href="https://www.linkedin.com/in/muhammad-abdullah-691a1026a/"><img alt="LinkedIn" src="https://img.shields.io/badge/linkedin-muhammad_abdullah-e4e4e7?style=flat-square&logo=linkedin&logoColor=e4e4e7&labelColor=09090b"></a>
</p>

### `$ cat about.txt`

I work on application and system security at ABHI Microfinance Bank, and spend most of my own time on vulnerability research in the open-source infrastructure everyone else builds on. Self-taught, still learning in public, and happiest when something that was supposed to be safe turns out not to be.

The background is offensive: CPTS, CRTA, the HackTheBox Pro Labs, and a long run of CTFs where I mostly play pwn and reverse engineering. Based in Islāmābād, doing an MS in Information Security at NUST.

### `$ ls ~/research --sort=date`

| ref | target | finding |
| --- | --- | --- |
| [GHSA-rq7v-q562-vwcq](https://github.com/argoproj/argo-cd/security/advisories/GHSA-rq7v-q562-vwcq) | Argo CD | Symlinks in a tar archive let a write land outside the extraction directory |
| [CVE-2026-112339](https://github.com/wazuh/wazuh/security/advisories/GHSA-v8ww-qhjh-j6w9) | Wazuh | `fluent-forward` never checks the certificate hostname, so any cert from the CA impersonates the collector |
| [MSRC Special Mention](https://msrc.microsoft.com/special-mention) | microsoft/kiota | Javadoc escaping runs in the wrong order, so an OpenAPI description becomes Java source |
| [5 advisories](https://github.com/better-auth/better-auth/security/advisories/GHSA-r4xp-prcw-77qf) | Better Auth | OAuth Proxy sign-in as another user, cross-customer Stripe billing, passkey origin checks, and more |
| [CVE-2026-74035](https://github.com/wazuh/wazuh/security/advisories/GHSA-27gv-q7q6-f5qh) · [CVE-2026-93346](https://github.com/wazuh/wazuh/security/advisories/GHSA-crrg-5qvw-8wjx) | Wazuh | Empty password skips the policy and reserved-user guard · brute-force limiter beaten by concurrent logins |
| [Apple 149035](https://support.apple.com/en-us/149035) | Apple XNU | Missing headroom check on the Skywalk TX checksum offset causes a kernel OOB copy |
| [CVE-2026-105801](https://github.com/openapi-generators/openapi-python-client/security/advisories/GHSA-5293-mq8x-g3xj) | openapi-python-client | A malicious OpenAPI document generates code that runs on import |
| [GHSA-f689-h8m7-3jp2](https://github.com/apple/containerization/security/advisories/GHSA-f689-h8m7-3jp2) | Apple Containerization | Unvalidated OCI descriptor digests allow path traversal in the content store |
| [4 CVEs](https://github.com/go-gitea/gitea/security/advisories/GHSA-ww9q-7j5q-hrv5) | Gitea | Token scope check after the handler, fork PR approval and status-check bypasses, cross-repo attachment leak |
| [2 advisories](https://github.com/renovatebot/renovate/security/advisories/GHSA-f2v7-35mm-3hx7) | Renovate | Command injection through unescaped manager arguments |

Plus fixes merged into Caddy, go-redis and Wazuh. The full list lives on [Contributions](https://iabdullah.vercel.app/contributions).

### `$ ls ~/tools`

| project | what it does |
| --- | --- |
| [pathhound-mcp](https://github.com/iabdullah215/pathhound-mcp) | MCP server that lets an LLM reason over a BloodHound graph: paths to Tier 0, blast radius, choke points |
| [ActiveDecoy](https://github.com/iabdullah215/ActiveDecoy) | Deploys believable Active Directory honey-objects to catch lateral movement |
| [GPO-Audit](https://github.com/iabdullah215/GPO-Audit) | Audits `Get-GPOReport` exports for hardening gaps, risky delegation and orphaned principals |
| [DeepTrace](https://github.com/iabdullah215/DeepTrace-IPDR) | IPDR system for flow-level traffic analysis, offline PCAP or live, detecting 23 attack types |
| [HeapHound](https://github.com/iabdullah215/HeapHound) | Pulls credentials, tokens and other artifacts out of Java `.hprof` heap dumps |
| [hwatlib](https://github.com/iabdullah215/hwatlib) | Python library of wrappers for recon, web enumeration, reverse shells and privesc |

### `$ cat certs.txt`

```
CPTS · CRTA · COAE · eJPT · ICCA · CNSP · CC · ISO/IEC 27001 Associate
HTB Pro Labs: Dante · Offshore · Zephyr · Solar · Full House · P.O.O
```

### `$ tail -n 5 ctf.log`

```
2026  Winner      Flag The Hack (Fortinet), onsite
2025  2nd Place   Hack Arena CTF (UET Peshawar), onsite
2025  Top 50      Black Hat MEA CTF Quals (Flagyard), online
2025  50th        PicoCTF, global
2024  Top 50      Black Hat MEA CTF Finals (Flagyard), onsite
```

<a href="https://iabdullah.vercel.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Images/footer-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="Images/footer-light.svg">
    <img alt="Pixel art of a figure in a beanbag at a glowing laptop under a starfield" src="Images/footer-dark.svg" width="100%">
  </picture>
</a>
