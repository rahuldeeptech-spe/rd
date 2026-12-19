# Security report 2026-12-19

Generated 2026-12-19 10:48 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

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

- **CVE-2026-146857** - Mitel MiCollab - Mitel MiCollab SQL Injection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146857)
- **CVE-2026-146859** - Mitel MiCollab - Mitel MiCollab OS Command Injection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146859)
- **CVE-2026-146868** - Mitel MiCollab and MiVoice - Mitel MiCollab and MiVoice Unrestricted Upload of File with Dangerous Type Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146868)
- **CVE-2026-146879** - Mitel MiCollab - Mitel MiCollab Use of Hard-coded Credentials Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146879)
- **CVE-2026-146888** - Mitel MiCollab - Mitel MiCollab OS Command Injection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146888)
- **CVE-2026-152070** - Acronis Acronis Backup - Acronis Backup Improper Authorization Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152070)
- **CVE-2026-152079** - Acronis Acronis Backup - Acronis Backup OS Command Injection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152079)
- **CVE-2026-155111** - Mitel MiCollab - Mitel MiCollab Initialization of a Resource with an Insecure Default Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155111)
- **CVE-2026-155112** - Mitel MiCollab - Mitel MiCollab OS Command Injection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155112)
- **CVE-2026-155117** - Mitel MiCollab - Mitel MiCollab Untrusted Search Path Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155117)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-128897** CVSS 10.0 CRITICAL - Server-Side request forgery \(SSRF\) vulnerability in Secomea GateManager allows Server Side Request Forgery. This issue affects GateManager: 11.9.626463021;0. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-128897)
- **CVE-2026-128899** CVSS 10.0 CRITICAL - External control of file name or path vulnerability in Secomea GateManager allows File Manipulation. This issue affects GateManager: 11.9.626463021;0. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-128899)
- **CVE-2026-132058** CVSS 10.0 CRITICAL - Perfex CRM is vulnerable to insecure deserialization of untrusted data at the /admin/authentication/ endpoint. The autologin \("remember me"\) cookie is passed to PHP's unserialize\(\) before authentication, which allows an… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-132058)
- **CVE-2026-155120** CVSS 10.0 CRITICAL - A command injection vulnerability in the NuPoint Unified Messaging \(NPM\) component of Mitel MiCollab through 10.3 \(10.3.0.18\) could allow an unauthenticated attacker to execute arbitrary commands within the context of t… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155120)
- **CVE-2026-155121** CVSS 10.0 CRITICAL - A command injection vulnerability in the NuPoint Unified Messaging \(NPM\) component of Mitel MiCollab through 10.3 \(10.3.0.18\) could allow an unauthenticated attacker to execute arbitrary commands within the context of t… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155121)
- **CVE-2026-110515** CVSS 9.9 CRITICAL - Authorization bypass through User-Controlled key vulnerability in Secomea GateManager allows Accessing Functionality Not Properly Constrained by ACLs and Exploiting Incorrectly Configured Access Control Security Levels.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-110515)
- **CVE-2026-127164** CVSS 9.9 CRITICAL - In LXD, a missing authorization vulnerability allows an authenticated attacker with edit permission on a profile in an unrestricted project to execute commands as root on the host of a multi-tenant LXD server. Profile u… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127164)
- **CVE-2026-146868** CVSS 9.9 CRITICAL - An arbitrary file upload vulnerability in the MiCollab Client Service component of Mitel MiCollab and MiVoice Business Solution Virtual Instance \(MiVB SVI\) could allow an authenticated attacker to upload a crafted file… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146868)
- **CVE-2026-153033** CVSS 9.9 CRITICAL - Incorrect permission assignment for critical resource in the migration rsync receiver in LXD allows an authenticated user with container creation permissions to access host block devices via transferring device nodes du… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153033)
- **CVE-2026-153034** CVSS 9.9 CRITICAL - OS command injection in xtables firewall rule teardown in LXD allows an authenticated user with container creation permissions to execute arbitrary commands as root on the host via shell metacharacters in an instance in… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153034)
- **CVE-2026-153047** CVSS 9.9 CRITICAL - Improper authorization in OVN network configuration in LXD allows an authenticated user in a restricted project to hijack external or cross-project IP addresses, intercept traffic, announce arbitrary BGP prefixes, and m… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153047)
- **CVE-2026-153050** CVSS 9.9 CRITICAL - Improper authorization in network device \(NIC\) handling in LXD allows an authenticated user in a restricted project to attach instances to disallowed host interfaces or networks, hijack IP addresses or network forwards,… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153050)
- **CVE-2026-153051** CVSS 9.9 CRITICAL - Improper privilege management and link following in disk devices and user namespace ID mapping in LXD allow an authenticated user in a restricted project \(or a local host user\) to read or write host files and block devi… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153051)
- **CVE-2026-153053** CVSS 9.9 CRITICAL - Improper authentication, authorization, and certificate validation in LXD allow a restricted client to bypass project isolation, obtain unrestricted access or cluster secrets, and access cross-project volumes via crafte… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153053)
- **CVE-2026-153054** CVSS 9.9 CRITICAL - Path traversal, symlink following, and race conditions in instance and volume imports, migrations, and refreshes in LXD allow an authenticated user in a restricted project to read, overwrite, or delete arbitrary host fi… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153054)
- **CVE-2026-153056** CVSS 9.9 CRITICAL - Improper authorization and race conditions in restricted project validation in LXD allow an authenticated user in a restricted project to set disallowed configuration options \(such as raw.lxc\), attach unauthorized host… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153056)
- **CVE-2026-128891** CVSS 9.8 CRITICAL - IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 could allow a remote attacker to execute arbitrary code due to use of a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-128891)
- **CVE-2026-129697** CVSS 9.8 CRITICAL - Missing authentication for critical function vulnerability in Myddleware allows unauthenticated attackers with network access to create users with role ROLE\_SUPER\_ADMIN, thereby take over the Myddleware instance. This i… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-129697)
- **CVE-2026-138673** CVSS 9.8 CRITICAL - Missing authentication for critical function vulnerability in EticSoft Bilgi Teknolojileri Anonim Şirketi SanalPosPRO PrestaShop Payment Module allows Authentication Bypass. This issue affects SanalPosPRO PrestaShop Pay… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138673)
- **CVE-2026-144039** CVSS 9.8 CRITICAL - Incorrect Privilege Assignment vulnerability in Marco van Wieren WPO365 wpo365-login allows Privilege Escalation.This issue affects WPO365: from n/a through 45.5. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144039)
- **CVE-2026-150834** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in WPZOOM Social Icons Widget &amp; Block by WPZOOM social-icons-widget-by-wpzoom allows Object Injection.This issue affects Social Icons Widget &amp; Block by WPZOOM: from n/a th… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150834)
- **CVE-2026-150849** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in Andy Moyle Church Admin church-admin allows Object Injection.This issue affects Church Admin: from n/a through 5.1.16. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150849)
- **CVE-2026-155119** CVSS 9.8 CRITICAL - A command injection vulnerability in the NuPoint Unified Messaging \(NPM\) component of Mitel MiCollab through 10.3 \(10.3.0.18\) could allow an unauthenticated attacker to execute arbitrary commands within the context of t… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155119)
- **CVE-2026-137925** CVSS 9.4 CRITICAL - An Execution with Unnecessary Privileges vulnerability in custom training jobs in Google Cloud Vertex AI prior to 2026-11-09 on Google Cloud allows an authenticated attacker permitted to create custom jobs to obtain the… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-137925)
- **CVE-2026-152009** CVSS 9.4 CRITICAL - Budibase is an open-source low-code platform. In affected versions before 4.0.0, the datasource plugin loader in packages/server/src/utilities/fileSystem/plugin.ts uses Node.js require\(\) to load a plugin in the main ser… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152009)
- ...and 22 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-5948-5q78-cvg6** HIGH - pretalx: Stored Cross-Site Scripting in Organiser Backend (pip:pretalx \(fixed 2026.2.0\)) - [source](https://github.com/advisories/GHSA-5948-5q78-cvg6)
- **GHSA-r86g-382c-jjp2** HIGH - TerriaJS Server allows server-side request forgery through incomplete reserved IP filtering (npm:terriajs-server \(fixed 5.0.0-alpha.2\)) - [source](https://github.com/advisories/GHSA-r86g-382c-jjp2)
- **GHSA-w2xj-4v44-6rqr** HIGH - plumber: Remote Code Execution and Arbitrary File Read from Untrusted Repositories (actions:getplumber/plumber \(fixed 0.3.87\), go:github.com/getplumber/plumber \(fixed 0.3.87\)) - [source](https://github.com/advisories/GHSA-w2xj-4v44-6rqr)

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
| node | 27 | 27.0.0-alpha.0.4.0 | - | - |
| php | 8.2 | 8.2.37 | 8.2.35 | - |
| php | 8.3 | 8.3.38 | 8.3.36 | - |
| php | 8.4 | 8.4.29 | 8.4.27 | - |
| php | 8.5 | 8.5.14 | 8.5.12 | - |

## Sources

| Source | Status | Items | Note |
|---|---|---|---|
| CISA Known Exploited Vulnerabilities | OK | 10 | catalog 2026.12.18 |
| NVD \(new CVEs\) | OK | 47 | 375 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 13 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 3 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 892 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
