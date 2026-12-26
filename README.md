# Security report 2026-12-26

Generated 2026-12-26 11:42 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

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

- **CVE-2026-146900** CVSS 9.9 CRITICAL - In Solace Event Broker before 10.26.11.15216, an integer overflow and resultant heap-based buffer overflow in the web transport \(HTTP/WebSocket\) message reassembly in the message engine allows remote unauthenticated att… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146900)
- **CVE-2026-103052** CVSS 9.8 CRITICAL - In RSA Authentication Manager before 8.9 P4, there is an unauthenticated remote code execution chain in the CT-KIP web service, a related issue to CVE-2026-90436. \(CT-KIP is RSA's protocol for provisioning SecurID token… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-103052)
- **CVE-2026-150062** CVSS 9.8 CRITICAL - Aviwest \(Haivision\) Streamhub before 4.0.0 allows authentication bypass . A hardcoded value can be used to forge a JWT, allowing for administrative access to Websocket resources on the Streamhub, exposing configuration… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150062)
- **CVE-2026-108172** CVSS 9.6 CRITICAL - Docusnap Server 15 before 15.0.528.26302 used an insecure JSON deserialization setting for processing snapshots supplied by discovery clients, and derives the passwords of the discovery clients using a static salt. Cons… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-108172)
- **CVE-2026-160087** CVSS 9.4 CRITICAL - authentik before 2026.5.9 and 2026.8.0 before 2026.8.7 contains an authentication bypass vulnerability in OAuth2 federated JWT handling that matches users only by username. Attackers who get a federated OIDC source to i… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160087)
- **CVE-2026-160090** CVSS 9.4 CRITICAL - OCO-Server before 1.3.0 contains an incorrect authorization vulnerability in CoreLogic::createDeploymentRule\(\) and editDeploymentRule\(\) that checks only group write permission, not per-computer deploy permission. Authen… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160090)
- **CVE-2026-112890** CVSS 9.3 CRITICAL - InfoScale License Management Service \(LMS\) 9 before 9.2.0 allows OS command injection. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-112890)
- **CVE-2026-160086** CVSS 9.3 CRITICAL - authentik before 2026.5.9 and 2026.8.0 before 2026.8.7 contains an authentication bypass vulnerability in the proxy outpost's nginx forward-auth handler that lets requests skip session checks. Unauthenticated attackers… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160086)
- **CVE-2026-160093** CVSS 9.3 CRITICAL - OpenSign before 3.3.1 contains a missing authorization vulnerability in the Parse class defaultdata\_Otp that allows unauthenticated attackers to forge email login codes for any account. Attackers holding the public Pars… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160093)
- **CVE-2026-160131** CVSS 9.3 CRITICAL - @​smenikdov/libreoffice-convert before 1.0.6 contains an OS command injection vulnerability in convertWordFiles\(\) that allows attackers to execute commands via unquoted outputDir and weakly validated extOutput arguments.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160131)
- **CVE-2026-110355** CVSS 9.2 CRITICAL - In imperia CMS before 11.8.0, the unauthenticated cgi-bin/site\_active.pl endpoint passes request parameters directly into Imperia::SiteActive-&gt;process, where the TEMPLATE parameter can be used as an Imperia view templat… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-110355)
- **CVE-2026-160088** CVSS 9.2 CRITICAL - Teable before 2026-11-26T23-38-15Z.4093 contains an improper authentication vulnerability in AppleStrategy.readProfile\(\) that trusts the unsigned user email field in the Apple callback. Unauthenticated attackers can omi… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160088)
- **CVE-2026-105084** CVSS 9.1 CRITICAL - translate5 before 7.40.6 enables an obsolete worker API endpoint for background processing. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-105084)
- **CVE-2026-150061** CVSS 9.1 CRITICAL - Haivision \(Aviwest\) Streamhub before 4.4.9 allows remote command execution. Poor neutralization/sanitization of an input value allows an authenticated user to remotely execute a Linux command under specific circumstance… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150061)
- **CVE-2026-160082** CVSS 9.1 CRITICAL - jackc pgx 5.0.0 before 5.14.0 contains an improper certificate host validation vulnerability in configTLS\(\) in pgconn/config.go when sslmode=verify-ca is used without a root certificate. Network attackers holding any pu… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160082)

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
| NVD \(new CVEs\) | OK | 15 | 194 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 9 more only mention one \(apps, plugins, libraries\) and are not l… |
| GitHub Advisory Database | OK | 0 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 893 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
