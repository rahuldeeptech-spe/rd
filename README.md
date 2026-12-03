# Security report 2026-12-03

Generated 2026-12-03 05:05 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (11)

- **CVE-2026-142294** CVSS 7.6 HIGH - Nginx Proxy Manager before 2.17.0 contains an authentication bypass vulnerability that allows attackers with stolen tokens to evade password-change revocation through the token refresh endpoint. Attackers can call GET /… - **watching: nginx** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-142294)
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

- **CVE-2026-142294** CVSS 7.6 HIGH - Nginx Proxy Manager before 2.17.0 contains an authentication bypass vulnerability that allows attackers with stolen tokens to evade password-change revocation through the token refresh endpoint. Attackers can call GET /… - **watching: nginx** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-142294)
- **CVE-2026-13136** CVSS 10.0 CRITICAL - An incorrect authorization in the remote service of Synology MailPlus Server before 4.0.1-21663 and 4.0.1-31663 allows remote attackers to read or write arbitrary files and conduct denial-of-service attacks in DSM. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-13136)
- **CVE-2026-138716** CVSS 10.0 CRITICAL - A stack-based buffer overflow vulnerability in the POP3 protocol parser used by WatchGuard Endpoint Security allows a remote, unauthenticated attacker to execute arbitrary code or crash the kernel driver by sending a sp… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138716)
- **CVE-2026-138718** CVSS 10.0 CRITICAL - A stack-based buffer overflow vulnerability in the POP3 proxy inspection driver in WatchGuard Endpoint Security allows a remote attacker able to influence a monitored POP3 session to corrupt kernel worker-thread stack m… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138718)
- **CVE-2026-141353** CVSS 10.0 CRITICAL - NASA Trick Simulation Environment prior to version 25.1.0 enables the "variable server" function by default with no authentication or IP allowlisting. A remote, unauthenticated attacker who can secure a connection to a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141353)
- **CVE-2026-115550** CVSS 9.9 CRITICAL - IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of special elements used in code \('code injection'\) related to an in-process san… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-115550)
- **CVE-2026-115555** CVSS 9.9 CRITICAL - IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote authenticated attacker to execute arbitrary code due to improper control of code generation during the import of arbitrary Python modules. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-115555)
- **CVE-2026-104695** CVSS 9.8 CRITICAL - Improper neutralization of special elements used in an SQL command \('SQL injection'\) vulnerability in 3K Yazılım ve Bilişim Sistemleri Smart Mite Web Konsol allows SQL Injection. This issue affects Smart Mite Web Konsol… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-104695)
- **CVE-2026-119106** CVSS 9.8 CRITICAL - IBM AIX 7.2, and 7.3 and VIOS 4.1 could allow a remote attacker to execute arbitrary code due to a heap-based buffer overflow. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-119106)
- **CVE-2026-121835** CVSS 9.8 CRITICAL - IBM AIX 7.2, and 7.3 and VIOS 4.1 could allow a remote attacker to execute arbitrary commands due to improper neutralization of special elements used in an OS command. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-121835)
- **CVE-2026-125618** CVSS 9.8 CRITICAL - IBM Aspera HTTP Gateway 1.4.1 through 2.3.5 could allow an unauthenticated user to execute arbitrary commands with elevated privileges on the system due to improper validation of user supplied input. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-125618)
- **CVE-2026-126756** CVSS 9.8 CRITICAL - The Listdom: AI-powered Business Directory with Classifieds Ads Listings plugin for WordPress is vulnerable to Deserialization of Untrusted Data in all versions up to, and including, 6.4.0 via the \`args\[atts\]\[lsd\_displa… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-126756)
- **CVE-2026-131965** CVSS 9.8 CRITICAL - The ActivityPub WordPress plugin before 9.4.4 does not properly validate the remote media it caches when displaying comments, allowing unauthenticated users to get PHP files stored in the uploads directory, which could… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-131965)
- **CVE-2026-136043** CVSS 9.8 CRITICAL - Incorrect Privilege Assignment vulnerability in ShopApper Mobile App for WooCommerce mobile-app-for-woocommerce allows Privilege Escalation.This issue affects Mobile App for WooCommerce: from n/a through 0.5.1. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-136043)
- **CVE-2026-142005** CVSS 9.8 CRITICAL - Wren:AM up to and including 15.3.0 deserializes the jato.clientSession request parameter of the legacy JATO user interface without restricting the classes that may be deserialized. The parameter is processed whenever a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-142005)
- **CVE-2026-75119** CVSS 9.8 CRITICAL - IBM iDb2 Mirror for i 7.4, 7.5, and 7.6 could allow a remote attacker to execute arbitrary CL commands due to improper authorization using user-supplied input. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-75119)
- **CVE-2025-15660** CVSS 9.6 CRITICAL - A use of cryptographically weak pseudo-random number generator \(PRNG\) in the redis of Synology MailPlus Server before 4.0.0-21657 and 4.0.0-31657 allows adjacent attackers to read or write arbitrary files and conduct de… - [source](https://nvd.nist.gov/vuln/detail/CVE-2025-15660)
- **CVE-2026-138715** CVSS 9.5 CRITICAL - A use-after-free vulnerability in WatchGuard Endpoint Security's POP3 traffic parser allows a remote, unauthenticated attacker to corrupt kernel memory and potentially execute arbitrary code by sending a POP3 command ov… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138715)
- **CVE-2026-138717** CVSS 9.5 CRITICAL - A stack-based buffer overflow vulnerability in WatchGuard Endpoint Security's POP3 traffic inspection allows a remote, unauthenticated attacker controlling the POP3 server side of a monitored session to corrupt kernel m… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138717)
- **CVE-2026-138720** CVSS 9.5 CRITICAL - An integer overflow vulnerability in WatchGuard Endpoint Security's kernel-mode UNC path conversion allows an attacker to trigger a kernel memory pool overflow by supplying a specially crafted UNC-format path whose leng… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138720)
- **CVE-2026-138721** CVSS 9.5 CRITICAL - A use-after-free vulnerability exists in WatchGuard Endpoint Security's rules translation component, where a cached reference to the current output expression is used after the object it points to has already been relea… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138721)
- **CVE-2026-59367** CVSS 9.4 CRITICAL - The embedded LDAP server provided by the spring-ldap-test artifact listens on every network interface of the host and accepts a fixed, publicly known administrative credential. EmbeddedLdapServer is intended as a test f… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-59367)
- **CVE-2026-132092** CVSS 9.3 CRITICAL - An issue was discovered in Django 6.1 before 6.1.4, 6.0 before 6.0.11, and 5.2 before 5.2.20. The \`range\` and \`in\` lookups are subject to SQL injection in a query involving aliases or key transforms containing percent s… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-132092)
- **CVE-2026-136666** CVSS 9.3 CRITICAL - WTW-NEKO provided by Wireless Tsukamoto CO., LTD. uses hard-coded credentials, which may allow an attacker to obtain administrative privileges on the affected product. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-136666)
- **CVE-2026-137330** CVSS 9.3 CRITICAL - vBulletin before 6.2.2 Patch Level 1, 6.2.3 Patch Level 1 and 6.2.4 Patch Level 1 contains a PHP object injection vulnerability in BBCode attachment settings parsed via the contententry\_editor render endpoint. Unauthent… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-137330)
- ...and 33 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-hhpj-h56m-9f2p** CRITICAL - Pion DTLS: Client authentication bypass through premature DTLS 1.2 session caching (go:github.com/pion/dtls/v2, go:github.com/pion/dtls/v3 \(fixed 3.1.14\), go:github.com/pion/dtls/v4 \(fixed 4.0.0-rc.6\)) - [source](https://github.com/advisories/GHSA-hhpj-h56m-9f2p)
- **GHSA-298x-3jqf-3wvc** HIGH - Malicious code in magique-ai \(PyPI\) (pip:magique-ai, pip:magique-ai) - [source](https://github.com/advisories/GHSA-298x-3jqf-3wvc)
- **GHSA-2m57-xxmh-v696** HIGH - Eclipse Theia: SSRF and internal response disclosure via request-service RPC (npm:@​theia/core \(fixed 1.73.0\), npm:@​theia/request \(fixed 1.73.0\)) - [source](https://github.com/advisories/GHSA-2m57-xxmh-v696)
- **GHSA-78g8-vm3p-97c6** HIGH - Theia WebSocket Origin Validation Bypass Enables Terminal Command Execution (npm:@​theia/core \(fixed 1.73.0\), npm:@​theia/terminal \(fixed 1.73.0\)) - [source](https://github.com/advisories/GHSA-78g8-vm3p-97c6)
- **GHSA-7w94-hxwm-gg99** HIGH - Waline: UserList stored XSS via unescaped commenter fields (npm:@​waline/client) - [source](https://github.com/advisories/GHSA-7w94-hxwm-gg99)
- **GHSA-8h64-cpq2-9h2g** HIGH - Laravel: Denial of service via crafted JSON request body (composer:laravel/framework \(fixed 13.38.0\), composer:laravel/framework \(fixed 12.74.0\)) - [source](https://github.com/advisories/GHSA-8h64-cpq2-9h2g)
- **GHSA-8jw7-8qw5-gqr3** HIGH - TYPO3 CMS Lowlevel permits unauthorized configuration changes through Scheduler (composer:typo3/cms-lowlevel \(fixed 14.3.7\)) - [source](https://github.com/advisories/GHSA-8jw7-8qw5-gqr3)
- **GHSA-9hmx-4f52-v64x** HIGH - node-tar: Decompression within the ratio limit is buffered in memory without backpressure, and zero-size entries queue without bound (npm:tar \(fixed 8.0.0\)) - [source](https://github.com/advisories/GHSA-9hmx-4f52-v64x)
- **GHSA-c3rg-jwq9-3233** HIGH - Convex Auth: Sign-in rate limiting bypass allows verification code brute force (npm:@​convex-dev/auth \(fixed 0.0.95\)) - [source](https://github.com/advisories/GHSA-c3rg-jwq9-3233)
- **GHSA-cffv-grgg-g429** HIGH - Fickling MLAllowlist analysis can miss non-allowlisted imports (pip:fickling \(fixed 0.1.12\)) - [source](https://github.com/advisories/GHSA-cffv-grgg-g429)
- **GHSA-cqhp-ggp7-58qj** HIGH - Pion DTLS: Client authentication bypass when client and server connections share a session store (go:github.com/pion/dtls/v2, go:github.com/pion/dtls/v3 \(fixed 3.1.14\), go:github.com/pion/dtls/v4 \(fixed 4.0.0-rc.6\)) - [source](https://github.com/advisories/GHSA-cqhp-ggp7-58qj)
- **GHSA-j7r2-xppq-m353** HIGH - websocket-driver: Memory exhaustion triggered by small fragment frames holding long-lived references to TCP reads (npm:websocket-driver \(fixed 0.8.2\)) - [source](https://github.com/advisories/GHSA-j7r2-xppq-m353)
- **GHSA-jm57-r6vj-mwg9** HIGH - Pion DTLS: Unbounded handshake cache allows remote memory exhaustion (go:github.com/pion/dtls/v3 \(fixed 3.1.13\), go:github.com/pion/dtls/v2) - [source](https://github.com/advisories/GHSA-jm57-r6vj-mwg9)
- **GHSA-m6fh-58r7-x697** HIGH - Fickling safety checks can miss dangerous standard-library imports (pip:fickling \(fixed 0.1.11\)) - [source](https://github.com/advisories/GHSA-m6fh-58r7-x697)
- **GHSA-m6xr-c2x3-g93f** HIGH - Malicious code in mrbios \(PyPI\) (pip:mrbios, pip:mrbios) - [source](https://github.com/advisories/GHSA-m6xr-c2x3-g93f)
- **GHSA-qmjc-65wp-7v34** HIGH - Malicious code in magique \(PyPI\) (pip:magique, pip:magique) - [source](https://github.com/advisories/GHSA-qmjc-65wp-7v34)
- **GHSA-v7c9-gjc9-fv7g** HIGH - TastyIgniter: Forged Webhook Payload Leads to Order Fraud Without Payment (composer:tastyigniter/ti-ext-payregister) - [source](https://github.com/advisories/GHSA-v7c9-gjc9-fv7g)
- **GHSA-vf52-ppm4-c35w** HIGH - OpenTelemetry Collector gRPC zstd decoder permits pre-authentication memory exhaustion (go:go.opentelemetry.io/collector/config/confighttp \(fixed 1.71.0\), go:go.opentelemetry.io/collector/config/configgrpc \(fixed 1.71.0\)) - [source](https://github.com/advisories/GHSA-vf52-ppm4-c35w)
- **GHSA-xm6h-2993-3ch9** HIGH - node-tar PathReservations.getDirs\(\) quadratic memory amplification via unbounded symlink linkpath depth — uncatchable OOM process kill (npm:tar \(fixed 8.0.0\)) - [source](https://github.com/advisories/GHSA-xm6h-2993-3ch9)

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
| CISA Known Exploited Vulnerabilities | OK | 0 | catalog 2026.11.30 |
| NVD \(new CVEs\) | OK | 58 | 1011 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 55 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 19 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 886 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
