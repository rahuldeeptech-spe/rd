# Security report 2026-12-27

Generated 2026-12-27 11:50 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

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

- **CVE-2026-160191** CVSS 9.8 CRITICAL - Use of hard-coded cryptographic key vulnerability in PruvaSoft Apinizer API GW allows Authentication Bypass. This issue affects Apinizer API GW: before 2027.01.02. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160191)
- **CVE-2026-160190** CVSS 9.4 CRITICAL - Missing authentication for critical function vulnerability in PruvaSoft Apinizer API GW allows Authentication Bypass. This issue affects Apinizer API GW: before 2027.01.02. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160190)
- **CVE-2026-156692** CVSS 9.3 CRITICAL - Joomla Extension - stackideas.com - Unauthenticated SQL injection in comment loading in EasyDiscuss extension 1.0.0-5.0.20 - The list of excluded comment ids of the comment loading request was inserted into the database… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156692)
- **CVE-2026-160205** CVSS 9.3 CRITICAL - dots.ocr through commit 36d7248 contains a code injection vulnerability in demo/demo\_gradio\_batch.py that allows unauthenticated attackers to run Python via the advanced script panel passed to exec\(\). Attackers reaching… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160205)
- **CVE-2026-160222** CVSS 9.3 CRITICAL - Kotori through 0.29.1 contains an eval injection vulnerability in get\_timedelta\(\) that allows unauthenticated attackers to execute Python by supplying non-date from or to query parameters. Attackers can send crafted val… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160222)
- **CVE-2026-160227** CVSS 9.3 CRITICAL - PGYER CodeFever before commit 21078db contains an improper restriction of excessive authentication attempts vulnerability in the resetPassword\(\) action of application/controllers/user.php. Unauthenticated attackers know… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160227)
- **CVE-2026-160235** CVSS 9.3 CRITICAL - Ycode 1.8.0 before 1.43.0 contains an authentication bypass vulnerability in verifyApiAuth\(\) in proxy.ts that fails open when getSupabaseEnvConfig\(\) returns null. Unauthenticated attackers can call protected /ycode/api/… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160235)
- **CVE-2026-160414** CVSS 9.3 CRITICAL - OpenSign through 3.3.3 contains an authentication bypass vulnerability that allows unauthenticated attackers to log in as contacts by using the contact's email address as both username and password. Attackers can authen… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160414)
- **CVE-2026-160415** CVSS 9.3 CRITICAL - Volumio before 4.264 contains an OS command injection vulnerability that allows unauthenticated attackers to invoke plugin methods through the Socket.IO callMethod event handler. Attackers reaching port 3000 can inject… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160415)
- **CVE-2026-156691** CVSS 9.2 CRITICAL - Joomla Extension - joomsky.com - Unauthenticated SQL injection in custom job field filters on PHP below 8.1 in JS Jobs extension 1.0.0-1.5.9 - Values of checkbox and multi-select custom job fields were inserted into the… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156691)
- **CVE-2023-54430** CVSS 9.1 CRITICAL - eventsource 1.0.0 before 3.0.0 contains an improper certificate validation vulnerability in the EventSource constructor that disables TLS verification when eventSourceInitDict omits rejectUnauthorized. Network-positione… - [source](https://nvd.nist.gov/vuln/detail/CVE-2023-54430)
- **CVE-2026-160189** CVSS 9.1 CRITICAL - Improper verification of cryptographic signature vulnerability in PruvaSoft Apinizer API GW allows Authentication Bypass. This issue affects Apinizer API GW: before 2027.01.02. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160189)
- **CVE-2026-160212** CVSS 9.1 CRITICAL - MySqlConnector 2.4.0 before 3.1.0 contains an improper certificate validation vulnerability in ServerSession that accepts any TLS certificate before authentication with SslMode=VerifyCA or VerifyFull. Network-positioned… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160212)
- **CVE-2026-160417** CVSS 9.1 CRITICAL - xmlseclibs before 3.2.1 and 4.0.0 before 5.0.3 contains an improper signature verification vulnerability in XMLSecurityKey::verifySignature\(\) that accepts empty or unset HMAC-SHA1 keys. Unauthenticated attackers can com… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160417)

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
| node | 27 | 27.0.0-alpha.0.5.0 | - | - |
| php | 8.2 | 8.2.37 | 8.2.35 | - |
| php | 8.3 | 8.3.38 | 8.3.36 | - |
| php | 8.4 | 8.4.29 | 8.4.27 | - |
| php | 8.5 | 8.5.14 | 8.5.12 | - |

## Sources

| Source | Status | Items | Note |
|---|---|---|---|
| CISA Known Exploited Vulnerabilities | OK | 0 | catalog 2026.12.23 |
| NVD \(new CVEs\) | OK | 14 | 262 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 22 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 0 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 893 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
