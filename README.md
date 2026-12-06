# Security report 2026-12-06

Generated 2026-12-06 14:27 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (10)

- **go 1.26** - REVIEW: upstream go 1.26 is 1.26.11, advisories.tsv is reviewed up to 1.26.10. Read the release notes for new security fixes and update the rules. - **watching: go**
- **go 1.27** - REVIEW: upstream go 1.27 is 1.27.4, advisories.tsv is reviewed up to 1.27.3. Read the release notes for new security fixes and update the rules. - **watching: go**
- **node 22** - REVIEW: upstream node 22 is 22.23.5, advisories.tsv is reviewed up to 22.23.4 and upstream marks it a security release. Read the release notes for new security fixes and update the rules. - **watching: node**
- **node 24** - REVIEW: upstream node 24 is 24.23.0, advisories.tsv is reviewed up to 24.22.1. Read the release notes for new security fixes and update the rules. - **watching: node**
- **node 26** - REVIEW: upstream node 26 is 26.14.0, advisories.tsv is reviewed up to 26.12.1. Read the release notes for new security fixes and update the rules. - **watching: node**
- **php 8.2** - REVIEW: upstream php 8.2 is 8.2.36, advisories.tsv is reviewed up to 8.2.35. Read the release notes for new security fixes and update the rules. - **watching: php**
- **php 8.3** - REVIEW: upstream php 8.3 is 8.3.37, advisories.tsv is reviewed up to 8.3.36. Read the release notes for new security fixes and update the rules. - **watching: php**
- **php 8.4** - REVIEW: upstream php 8.4 is 8.4.28, advisories.tsv is reviewed up to 8.4.27. Read the release notes for new security fixes and update the rules. - **watching: php**
- **php 8.5** - REVIEW: upstream php 8.5 is 8.5.13, advisories.tsv is reviewed up to 8.5.12. Read the release notes for new security fixes and update the rules. - **watching: php**
- **node 27** - REVIEW: new node branch 27 exists upstream but advisories.tsv has no rule for it \(it falls back to the 'newer' rule\). - **watching: node**

## Actively exploited (CISA KEV, added in window)

No new entries in the window.

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-145650** CVSS 10.0 CRITICAL - pnpm from 12.0.0 before 12.10.0 contains a path traversal vulnerability that allows malicious dependencies to write files outside the store via a crafted manifest version string. When enable-global-virtual-store is enab… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145650)
- **CVE-2026-145672** CVSS 10.0 CRITICAL - BerriAI LiteLLM before 1.103.10, 1.104.x before 1.104.8, 1.105.x before 1.105.6, and 1.106.x before 1.106.5 contains an unauthenticated file read vulnerability on Enterprise-licensed proxies, where callback parameters s… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145672)
- **CVE-2026-141056** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in ExpressTech Quiz And Survey Master quiz-master-next allows Object Injection.This issue affects Quiz And Survey Master: from n/a before 11.3.3. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141056)
- **CVE-2026-144937** CVSS 9.4 CRITICAL - A vulnerability has been found in Tenda AC5 03.03.14.11. Affected is the function app\_set\_ucloud\_info\_manage\_en of the component ucloud. Such manipulation leads to stack-based buffer overflow. The attack can be executed… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144937)
- **CVE-2026-144988** CVSS 9.3 CRITICAL - A vulnerability has been found in TOTOLINK CA1200-PoE 5.9c.3994\_B20190326. This affects the function Form\_Login of the file /bin/lighttpd. The manipulation of the argument authCode leads to improper authentication. Remo… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144988)
- **CVE-2026-144990** CVSS 9.3 CRITICAL - A vulnerability was found in TOTOLINK CA1200-PoE 5.9c.3994\_B20190326. This impacts the function NTPSyncWithHost in the library lib/cste\_modules/system.so. The manipulation of the argument hostTime results in os command… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144990)
- **CVE-2026-144994** CVSS 9.3 CRITICAL - A security flaw has been discovered in TOTOLINK CA1200-PoE 5.9c.3994\_B20190326. Affected by this issue is some unknown functionality of the file web\_cste/cgi-bin/downloadFlile.cgi. Performing a manipulation of the argum… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144994)
- **CVE-2026-145620** CVSS 9.3 CRITICAL - Snipe-IT before 8.8.0 contains a stored cross-site scripting vulnerability because uploaded-file notes are HTML-encoded once but parsed twice, via the gallery lightbox anchor's data-footer attribute and the ekko-lightbo… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145620)
- **CVE-2026-145627** CVSS 9.3 CRITICAL - Snipe-IT from 8.7.0 before 8.8.0 contains a CSS injection vulnerability that allows superusers to bypass the Custom CSS sanitizer by using CSS-escaped at-keywords. Attackers can save escaped @​import rules in branding se… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145627)
- **CVE-2026-145653** CVSS 9.3 CRITICAL - Obot 0.8.0 before 0.28.2 does not verify that the user completing an OAuth sign-in to a remote MCP server is the user who started it, so the upstream token is stored for the initiator. An authenticated attacker can star… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145653)
- **CVE-2026-145654** CVSS 9.3 CRITICAL - Obot from 0.21.1 before 0.28.2 contains an authorization bypass vulnerability that allows authenticated users to skip MCP server access checks by renaming themselves to anonymous. Attackers who know a target MCP server… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145654)
- **CVE-2026-145659** CVSS 9.3 CRITICAL - ARTEX from 0.6.0 before 0.7.0 contains an IP pinning bypass vulnerability that lets proxy-routed requests skip the target gate's approved-address check. Requests routed through the recording proxy or a per-tool proxy by… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145659)
- **CVE-2026-145606** CVSS 9.2 CRITICAL - Contrast before 1.26.2 ships guest images with systemd-gpt-auto-generator enabled, which at boot mounts or activates plaintext, unverified swap, home, srv, var, and var/tmp partitions found on the root disk. A malicious… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145606)
- **CVE-2026-145755** CVSS 9.1 CRITICAL - The OpenSAML C++ library before 3.3.2, as used by the Shibboleth Service Provider \(e.g., before 3.6.1 on Windows\), combines message processing and security features in a way that lets an unauthenticated remote attacker… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145755)

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

No matching advisories in the window.

## Node.js releases in window

No Node.js release in the window.

## Tracked versions (upstream latest vs advisories.tsv)

| Runtime | Branch | Upstream latest | advisories.tsv fixed | Reviewed up to |
|---|---|---|---|---|
| go | 1.26 | 1.26.11 | 1.26.10 | - |
| go | 1.27 | 1.27.4 | 1.27.3 | - |
| node | 22 | 22.23.5 | 22.23.4 | - |
| node | 24 | 24.23.0 | 24.22.1 | - |
| node | 26 | 26.14.0 | 26.12.1 | - |
| node | 27 | 27.0.0-alpha.0.2.0 | - | - |
| php | 8.2 | 8.2.36 | 8.2.35 | - |
| php | 8.3 | 8.3.37 | 8.3.36 | - |
| php | 8.4 | 8.4.28 | 8.4.27 | - |
| php | 8.5 | 8.5.13 | 8.5.12 | - |

## Sources

| Source | Status | Items | Note |
|---|---|---|---|
| CISA Known Exploited Vulnerabilities | OK | 0 | catalog 2026.12.04 |
| NVD \(new CVEs\) | OK | 14 | 178 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 17 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 0 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 886 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
