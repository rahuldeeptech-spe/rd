# Security report 2026-12-28

Generated 2026-12-28 14:22 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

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

- **CVE-2026-160317** CVSS 10.0 CRITICAL - A vulnerability was detected in Tektronix Series DPO up to 2.24.4/2.26.13/2.28.19. Affected is an unknown function of the component SetSFPAdapterInfo daemon. Performing a manipulation results in os command injection. Re… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160317)
- **CVE-2026-160603** CVSS 10.0 CRITICAL - A vulnerability was detected in Mercury MAX1500G 1.0\_1.0.3\_Build\_20240624\_Rel.41062. This vulnerability affects unknown code of the file /bin/dms of the component dms. The manipulation of the argument cmd with the input… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160603)
- **CVE-2026-160651** CVSS 10.0 CRITICAL - sshpiper before 1.6.4 contains an authentication bypass vulnerability in the kubernetes and yaml plugins, whose TestPassword\(\) functions return true without configured htpasswd or authorized\_keys. Unauthenticated remote… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160651)
- **CVE-2026-138599** CVSS 9.8 CRITICAL - Pexip Infinity before 41.2, plus 42.0, is affected by improper input validation that allows a remote attacker to execute code remotely as an unprivileged user on a Pexip Infinity Conferencing Node. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138599)
- **CVE-2026-160691** CVSS 9.5 CRITICAL - Geode Server \(geode-sdk/server\) 0.39.2 before 0.61.2 treats a GitHub app installation token scoped to a single repository, including a GitHub Actions GITHUB\_TOKEN, as proof of the repository owner's identity when the PO… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160691)
- **CVE-2026-149663** CVSS 9.4 CRITICAL - Wing FTP Server is vulnerable to Privilege Escalation. The web panel stores its session files in Lua format and loads them with the loadfile\(\) function without escaping their contents, so any data written into a session… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149663)
- **CVE-2026-160639** CVSS 9.4 CRITICAL - Radar 1.4.4 before 1.21.5 contains a remote code execution vulnerability that allows users who can edit Secrets to run commands via untrusted kubeconfig exec plugins in handleCAPIClusterConnect\(\). Attackers can plant a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160639)
- **CVE-2026-160690** CVSS 9.4 CRITICAL - Geode Server \(geode-sdk/server\) 0.36.0 before 0.61.2 does not verify that a GitHub access token submitted to the POST /v1/login/github/token endpoint was issued to the server's own OAuth application. A remote attacker w… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160690)
- **CVE-2026-157206** CVSS 9.3 CRITICAL - Path traversal: '/absolute/pathname/here' and Improper neutralization of special elements used in an SQL command \('SQL injection'\) vulnerability in thinkm MiAPS Hybrid allows Path Traversal and SQL Injection. This issue… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-157206)
- **CVE-2026-157923** CVSS 9.3 CRITICAL - Joomla Extension - templaza.com - Unauthenticated SQL injection in the Date view in TZ Portfolio+ extension 1.0.0-2.7.5 - The char request value of the site Date view was concatenated into a database query without quoti… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-157923)
- **CVE-2026-157948** CVSS 9.3 CRITICAL - Joomla Extension - templaza.com - Unauthenticated SQL injection in the Date view in TZ Portfolio extension 4.0.0-5.0.1 - The char request value of the site Date view was concatenated into a database query without quotin… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-157948)
- **CVE-2026-160320** CVSS 9.3 CRITICAL - A flaw has been found in QiYou iYouInstaller 7.2.0.187. Affected by this vulnerability is the function sub\_140001754 in the library JYWinRing0.sys of the component Kernel-Mode Driver. Executing a manipulation of the arg… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160320)
- **CVE-2026-160487** CVSS 9.3 CRITICAL - A security vulnerability has been detected in TRENDnet TEW-632BRP 1.10B32. Impacted is the function httpd\_main of the file /sbin/httpd of the component HNAP Handler. Such manipulation leads to missing authorization. It… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160487)
- **CVE-2026-160657** CVSS 9.3 CRITICAL - Papercut SMTP 8.0.0 before 8.1.1 contains a missing authentication vulnerability in the PUT /api/rules handler that allows unauthenticated attackers to store Invoke Process rules. Attackers can set ProcessToRun and Proc… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160657)
- **CVE-2026-160675** CVSS 9.3 CRITICAL - Magic before 24.5.19 contains an unverified password change vulnerability in the magic.auth.change-password slot that allows attackers to reset passwords without the old password or role verification. Attackers can regi… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160675)
- **CVE-2026-160697** CVSS 9.3 CRITICAL - LeedRSS Leed before 1.16.1 allows unauthenticated remote code execution because the installPlugin action in action.php omits an authentication check, allowing a remote user to invoke Plugin::install\(\) in Plugin.class.ph… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160697)
- **CVE-2026-160819** CVSS 9.3 CRITICAL - XWiki Platform is a generic wiki platform. Any user with view right on the page WikiManager.CreateWiki, which includes unauthenticated users by default, can execute arbitrary code on the server with the rights of the au… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160819)
- **CVE-2026-160694** CVSS 9.1 CRITICAL - ITfoxtec.Identity.Saml2 before 4.23.1 verifies the signature of an HTTP-Redirect binding message over a query string rebuilt by its own regex-based parser, but reads the SAML message itself from the web framework's pars… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160694)
- **CVE-2026-160692** CVSS 9.0 CRITICAL - Geode Server \(geode-sdk/server\) 0.1.0 before 0.61.3 keys GitHub device-flow login attempts by client IP address, and the POST /v1/login/github endpoint returns an existing unexpired login attempt to any client with the… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160692)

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
| NVD \(new CVEs\) | OK | 19 | 388 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 12 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 0 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 893 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
