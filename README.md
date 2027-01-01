# Security report 2027-01-01

Generated 2027-01-01 13:41 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (13)

- **CVE-2026-163632** CVSS 8.3 HIGH - nginx-stream-upsync-module 1.0.0 before 1.4.0 contains an out-of-bounds write vulnerability in src/ngx\_stream\_upsync\_module.c caused by unchecked lengths when copying Consul or etcd reply data. Attackers controlling the… - **watching: nginx** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163632)
- **CVE-2026-163755** CVSS 8.2 HIGH - php-http/message before 1.17.0 contains an incorrect domain matching vulnerability in Cookie::matchDomain\(\) that allows attackers to receive cookies for unrelated domains via a flawed word-boundary regex. Attackers cont… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163755)
- **CVE-2026-161911** UNSCORED - PHP::Serialization::XS versions before 0.13 for Perl read outside the input in unserialize via unchecked lengths. PHP::Serialization::XS converts the output of PHP's serialize\(\) into Perl data structures, using XS for u… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161911)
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

- **CVE-2026-160777** - Halo Service Solutions HaloPSA - Halo Service Solutions HaloPSA Authentication Bypass Using an Alternate Path or Channel Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160777)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-163632** CVSS 8.3 HIGH - nginx-stream-upsync-module 1.0.0 before 1.4.0 contains an out-of-bounds write vulnerability in src/ngx\_stream\_upsync\_module.c caused by unchecked lengths when copying Consul or etcd reply data. Attackers controlling the… - **watching: nginx** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163632)
- **CVE-2026-163755** CVSS 8.2 HIGH - php-http/message before 1.17.0 contains an incorrect domain matching vulnerability in Cookie::matchDomain\(\) that allows attackers to receive cookies for unrelated domains via a flawed word-boundary regex. Attackers cont… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163755)
- **CVE-2026-161911** UNSCORED - PHP::Serialization::XS versions before 0.13 for Perl read outside the input in unserialize via unchecked lengths. PHP::Serialization::XS converts the output of PHP's serialize\(\) into Perl data structures, using XS for u… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161911)
- **CVE-2026-156884** CVSS 9.8 CRITICAL - Pexip Infinity before 41.3, plus 42.0 and 42.1, is affected by improper input validation that allows a remote attacker to trigger an abort or execute code remotely as an unprivileged user on a Pexip Infinity Conferencin… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156884)
- **CVE-2026-163672** CVSS 9.8 CRITICAL - Improper neutralization of special elements used in an SQL command \('SQL injection'\) vulnerability in eanygo SadernT. This issue affects SadernT: 4.2.27.25 and earlier. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163672)
- **CVE-2026-149358** CVSS 9.3 CRITICAL - CAREL boss, boss one and boss micro before Service Pack 1.15.0, and CAREL boss mini before Service Pack 1.15.0 hotfix 20260501, contain a built-in privileged service account with predictable credentials. An unauthentica… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149358)
- **CVE-2026-162960** CVSS 9.3 CRITICAL - A security vulnerability has been detected in Linksys RE6700 1.2.07.001. Affected is the function systemCommand/pingstart in the library mod\_form.so. The manipulation of the argument command/ping\_times/ping\_size leads t… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-162960)
- **CVE-2026-163604** CVSS 9.3 CRITICAL - In Craft CMS 5.12.8 and 6.0.0-beta.6, RelationArgumentHandler::getIds\(\) passes the criteria of the relatedToEntries, relatedToAssets, relatedToCategories, relatedToTags and relatedToUsers GraphQL arguments to the elemen… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163604)
- **CVE-2026-163630** CVSS 9.3 CRITICAL - imagemagick-webui before 1.1.10 contains an authentication bypass vulnerability that allows unauthenticated attackers to forge login tokens using a default, publicly published jwt\_secret value. Attackers can sign HS256… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163630)
- **CVE-2026-163684** CVSS 9.3 CRITICAL - AgentBox before 0.39.0 contains an argument injection vulnerability in the relay's handleGitRpc\(\) function that allows code inside a box to execute host commands via unsanitized git remote values. Attackers, including p… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163684)
- **CVE-2026-163740** CVSS 9.3 CRITICAL - Dolibarr ERP CRM 8.0.0 through 24.0.4 contains an authentication bypass vulnerability in check\_user\_password\_ldap\(\) that allows unauthenticated attackers to log in by submitting an empty password. Attackers who know a l… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163740)
- **CVE-2026-163741** CVSS 9.3 CRITICAL - OpenGRC before 1.1.0 contains a missing authentication vulnerability in the vendor portal survey access page that allows unauthenticated attackers to overwrite vendor user passwords via the setPassword\(\) action. Attacke… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163741)
- **CVE-2026-163768** CVSS 9.3 CRITICAL - WGDashboard 4.3.0 before 4.3.5 contains an improper restriction of excessive authentication attempts vulnerability that allows unauthenticated attackers to take over client accounts by brute-forcing six-digit reset toke… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163768)
- **CVE-2026-160909** CVSS 9.0 CRITICAL - Joomla Extension - joomboost.com - Uploads, imports and embed codes bypass member rights, file type and quota checks in JoomVideos extension 1.0.0-6.2.0 - Not every form for uploads, imports and embed codes applied the… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160909)
- **CVE-2026-163753** CVSS 4.8 MEDIUM - php-zip \(nelexa/zip\) before 4.2.0 contains an incorrect permission assignment vulnerability in ZipFile::extractTo\(\) that applies archive-stored Unix modes via chmod\(\) without clearing bits. Attackers can supply crafted… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-163753)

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
| CISA Known Exploited Vulnerabilities | OK | 1 | catalog 2026.12.31 |
| NVD \(new CVEs\) | OK | 15 | 335 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 16 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 0 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 894 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
