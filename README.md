# Security report 2027-01-02

Generated 2027-01-02 12:17 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (10)

- **go 1.26** - REVIEW: upstream go 1.26 is 1.26.12, advisories.tsv is reviewed up to 1.26.10. Read the release notes for new security fixes and update the rules. - **watching: go**
- **go 1.27** - REVIEW: upstream go 1.27 is 1.27.5, advisories.tsv is reviewed up to 1.27.3. Read the release notes for new security fixes and update the rules. - **watching: go**
- **node 22** - REVIEW: upstream node 22 is 22.24.0, advisories.tsv is reviewed up to 22.23.4 and upstream marks it a security release. Read the release notes for new security fixes and update the rules. - **watching: node**
- **node 24** - REVIEW: upstream node 24 is 24.24.0, advisories.tsv is reviewed up to 24.22.1 and upstream marks it a security release. Read the release notes for new security fixes and update the rules. - **watching: node**
- **node 26** - REVIEW: upstream node 26 is 26.15.1, advisories.tsv is reviewed up to 26.12.1. Read the release notes for new security fixes and update the rules. - **watching: node**
- **php 8.2** - REVIEW: upstream php 8.2 is 8.2.37, advisories.tsv is reviewed up to 8.2.35. Read the release notes for new security fixes and update the rules. - **watching: php**
- **php 8.3** - REVIEW: upstream php 8.3 is 8.3.38, advisories.tsv is reviewed up to 8.3.36. Read the release notes for new security fixes and update the rules. - **watching: php**
- **php 8.4** - REVIEW: upstream php 8.4 is 8.4.29, advisories.tsv is reviewed up to 8.4.27. Read the release notes for new security fixes and update the rules. - **watching: php**
- **php 8.5** - REVIEW: upstream php 8.5 is 8.5.14, advisories.tsv is reviewed up to 8.5.12. Read the release notes for new security fixes and update the rules. - **watching: php**
- **node 27** - REVIEW: new node branch 27 exists upstream but advisories.tsv has no rule for it \(it falls back to the 'newer' rule\). - **watching: node**

## Actively exploited (CISA KEV, added in window)

No new entries in the window.

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-160013** CVSS 9.9 CRITICAL - Improper Control of Generation of Code \('Code Injection'\) vulnerability in Wasiliy Strecker Contest Gallery contest-gallery allows Remote Code Inclusion.This issue affects Contest Gallery: from n/a before 35.0.3. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160013)
- **CVE-2026-156503** CVSS 9.8 CRITICAL - The TranslatePress – Translate Multilingual sites with AI Translation plugin for WordPress is vulnerable to Sensitive Information Exposure in all versions up to, and including, 3.4.3 via the 'language' parameter of trp-… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156503)
- **CVE-2026-149358** CVSS 9.3 CRITICAL - CAREL boss, boss one and boss micro before Service Pack 1.15.0, and CAREL boss mini before Service Pack 1.15.0 hotfix 20260501, contain a built-in privileged service account with predictable credentials. An unauthentica… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149358)
- **CVE-2026-163802** CVSS 9.3 CRITICAL - A vulnerability has been found in D-Link DCS-932L 1.14.04. This impacts the function websKernalParameter of the file /bin/alphapd. Such manipulation of the argument Currenttime leads to os command injection. The attack… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163802)
- **CVE-2026-163905** CVSS 9.3 CRITICAL - NocoBase before 2.2.59 contains an incorrect authorization vulnerability in the @​nocobase/database Repository that allows authenticated users to access unauthorized collections by supplying a targetCollection or values.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163905)
- **CVE-2026-163973** CVSS 9.3 CRITICAL - Data-Analysis-Agent before 1.7.2 contains an unauthenticated remote code execution vulnerability that allows network attackers to launch stdio MCP servers via POST /api/mcp/servers without credentials. Attackers can reg… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163973)
- **CVE-2026-163975** CVSS 9.3 CRITICAL - OpenLearnX before 3.0.1 contains an authentication bypass vulnerability in the wallet\_login\(\) handler for POST /api/auth/wallet-login because verify\_wallet\_signature\(\) is a stub returning True. Unauthenticated attackers… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163975)
- **CVE-2027-26730** CVSS 9.3 CRITICAL - Cozy-Nest through 2.4.4 contains a missing authentication vulnerability in the get\_image and delete\_image handlers that allows unauthenticated attackers to read and delete arbitrary files via the path parameter. Attacke… - [source](https://nvd.nist.gov/vuln/detail/CVE-2027-26730)
- **CVE-2027-26756** CVSS 9.3 CRITICAL - Jellyfin-MonWUI-Plugin \(JMSFusion\) through 3.7.0 contains a missing authentication vulnerability in JMSFusionApiController and SliderAssetsController that allows unauthenticated attackers to change plugin configuration… - [source](https://nvd.nist.gov/vuln/detail/CVE-2027-26756)
- **CVE-2027-26760** CVSS 9.3 CRITICAL - drag-drop-content-types-strapi5 before 1.1.1 contains a missing authentication vulnerability that allows unauthenticated attackers to access arbitrary content types via admin routes registered with auth disabled. Attack… - [source](https://nvd.nist.gov/vuln/detail/CVE-2027-26760)
- **CVE-2026-163937** CVSS 9.2 CRITICAL - Cloud Commander before 19.25.2 contains an improper restriction of excessive authentication attempts vulnerability in server/server.js that allows unauthenticated attackers to bypass login rate limiting. Attackers can r… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163937)
- **CVE-2027-26759** CVSS 9.2 CRITICAL - AudioBookRequest before 2.0.4 contains a missing authentication vulnerability in the POST /init/hx-init setup endpoint that allows unauthenticated attackers to create root administrators after restarts. Attackers can se… - [source](https://nvd.nist.gov/vuln/detail/CVE-2027-26759)
- **CVE-2026-163891** CVSS 9.1 CRITICAL - PGYER CodeFever before commit a698d5a contains a two-factor authentication bypass vulnerability that allows attackers with a user's password to brute force verification codes. Attackers can send repeated requests to POS… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163891)
- **CVE-2026-163962** CVSS 9.1 CRITICAL - TrailSnap before 0.23.1 contains an improper restriction of excessive authentication attempts vulnerability in the password reset flow of package/server/app/api/auth.py that allows unauthenticated attackers to guess sec… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163962)

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

No matching advisories in the window.

## Node.js releases in window

No Node.js release in the window.

## Tracked versions (upstream latest vs advisories.tsv)

| Runtime | Branch | Upstream latest | advisories.tsv fixed | Reviewed up to |
|---|---|---|---|---|
| go | 1.26 | 1.26.12 | 1.26.10 | - |
| go | 1.27 | 1.27.5 | 1.27.3 | - |
| node | 22 | 22.24.0 | 22.23.4 | - |
| node | 24 | 24.24.0 | 24.22.1 | - |
| node | 26 | 26.15.1 | 26.12.1 | - |
| node | 27 | 27.0.0-alpha.0.6.0 | - | - |
| php | 8.2 | 8.2.37 | 8.2.35 | - |
| php | 8.3 | 8.3.38 | 8.3.36 | - |
| php | 8.4 | 8.4.29 | 8.4.27 | - |
| php | 8.5 | 8.5.14 | 8.5.12 | - |

## Sources

| Source | Status | Items | Note |
|---|---|---|---|
| CISA Known Exploited Vulnerabilities | OK | 0 | catalog 2026.12.31 |
| NVD \(new CVEs\) | OK | 14 | 261 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 11 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 0 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 894 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
