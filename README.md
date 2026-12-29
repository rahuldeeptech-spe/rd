# Security report 2026-12-29

Generated 2026-12-29 13:35 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (14)

- **CVE-2026-161175** CVSS 8.8 HIGH - python-arango-async is the official asynchronous Python driver for ArangoDB. From 0.0.1 until 1.2.4, StandardCollection.\_build\_filter\_conditions in arangoasync/collection.py inserts caller-controlled keys from the filte… - **watching: python** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161175)
- **CVE-2026-161190** CVSS 8.8 HIGH - python-arango is the official Python driver for ArangoDB. From 7.6.1 until 8.3.4, build\_filter\_conditions\(\) in arango/utils.py inserts caller-controlled filter field names into AQL query text rather than passing the nam… - **watching: python** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161190)
- **CVE-2026-161185** CVSS 7.7 HIGH - Nginx UI is a web user interface for the Nginx web server. Prior to 2.9.0, the TestHealthCheck endpoint at POST /api/site\_navigation/test\_health\_check/:id does not enforce the secure-session check used by other privileg… - **watching: nginx** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161185)
- **CVE-2026-161188** CVSS 7.5 HIGH - Nginx UI is a web user interface for the Nginx web server. From 2.5.3 until 3.0.0, the authenticated /api/debug router exposes an in-memory store of audited requests and responses to callers including read-only api:read… - **watching: nginx** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161188)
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

- **CVE-2026-139968** - Six Apart Movable Type - Six Apart Movable Type Code Injection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-139968)
- **CVE-2026-152654** - SonicWall SMA1000 Appliances - SonicWall SMA1000 Appliances Authentication Bypass Using an Alternate Path or Channel Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152654)
- **CVE-2026-155261** - Rocket Software Rocket Terminal Emulator - Rocket Software Rocket Terminal Emulator Missing Authentication for Critical Function Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155261)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-161175** CVSS 8.8 HIGH - python-arango-async is the official asynchronous Python driver for ArangoDB. From 0.0.1 until 1.2.4, StandardCollection.\_build\_filter\_conditions in arangoasync/collection.py inserts caller-controlled keys from the filte… - **watching: python** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161175)
- **CVE-2026-161190** CVSS 8.8 HIGH - python-arango is the official Python driver for ArangoDB. From 7.6.1 until 8.3.4, build\_filter\_conditions\(\) in arango/utils.py inserts caller-controlled filter field names into AQL query text rather than passing the nam… - **watching: python** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161190)
- **CVE-2026-161185** CVSS 7.7 HIGH - Nginx UI is a web user interface for the Nginx web server. Prior to 2.9.0, the TestHealthCheck endpoint at POST /api/site\_navigation/test\_health\_check/:id does not enforce the secure-session check used by other privileg… - **watching: nginx** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161185)
- **CVE-2026-161188** CVSS 7.5 HIGH - Nginx UI is a web user interface for the Nginx web server. From 2.5.3 until 3.0.0, the authenticated /api/debug router exposes an in-memory store of audited requests and responses to callers including read-only api:read… - **watching: nginx** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161188)
- **CVE-2026-145722** CVSS 10.0 CRITICAL - Local file inclusion in Systancia CyberElements Gate \(formerly IPdiva\) through 8.9.1 and CyberElements Cleanroom through 4.6.1. A remote attacker could exploit it in order to execute arbitrary commands on the server. Wh… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145722)
- **CVE-2026-160913** CVSS 9.9 CRITICAL - Improper link resolution before file access \('link following'\) in RdiffRepo.fstat\(\) in rdiffweb/core/librdiff.py in ikus-soft rdiffweb 7.2.2 and earlier \(since 2.4.0\) allows an authenticated user to read other users' ba… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160913)
- **CVE-2026-161178** CVSS 9.9 CRITICAL - Arkeep is a self-hosted backup management tool for multiple servers built on Restic and Rclone. Prior to 0.6.0, an authenticated user with the non-admin user role can execute arbitrary shell commands on any agent host b… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161178)
- **CVE-2026-161180** CVSS 9.9 CRITICAL - Borg Backup Server is a GUI manager for multiple Borg endpoints. Prior to 2.94.1, an authenticated non-admin user with access to an agent and the agent-scoped manage\_plans permission can execute operating-system command… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161180)
- **CVE-2026-161262** CVSS 9.9 CRITICAL - ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.0 until 3.12.10, requests under /\_admin/aardvark/ receive an internal superuser context before authorization. An authenticated u… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161262)
- **CVE-2026-161268** CVSS 9.9 CRITICAL - ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.12, Foxx management actions under /\_admin/foxx/ lack an authorization check for running service JavaScript in the unrestrict… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161268)
- **CVE-2026-161273** CVSS 9.9 CRITICAL - ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.9, self-hosted deployments that do not explicitly configure JavaScript security allowlists permit server-side JavaScript, in… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161273)
- **CVE-2026-161281** CVSS 9.9 CRITICAL - ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.11, POST /\_api/tasks accepts a client-controlled isSystem flag and uses it to select the unrestricted internal JavaScript se… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161281)
- **CVE-2026-161211** CVSS 9.8 CRITICAL - The Nu Html Checker \(vnu\) checks HTML, CSS, and SVG documents for conformance. Prior to 26.12.22, web-service deployments using nu.validator.servlet.Main, vnu.war, or the Docker image accepted untrusted schema locations… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161211)
- **CVE-2026-161269** CVSS 9.8 CRITICAL - ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.8 until 3.12.11, ES256 JWT folder mode trusts the token's algorithm header and can use an EC public-key PEM as an HS256 HMAC key… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161269)
- **CVE-2026-156984** CVSS 9.6 CRITICAL - The debug server under /debug/ is limited to root-org SERVER\_ADMIN users. The server displays a number of debug "profile"s. The logs profile shows the server’s in-memory log ring. It is possible to inject unsanitized ht… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156984)
- **CVE-2026-160829** CVSS 9.4 CRITICAL - LuCI luci-app-firewall through 25.12.7 contains a stored cross-site scripting vulnerability in rule\_src\_txt\(\) that places unescaped DHCP host names into a data-tooltip attribute rendered as HTML. Adjacent network attack… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160829)
- **CVE-2026-161556** CVSS 9.4 CRITICAL - Multica Desktop through 0.19.0 contains an origin validation vulnerability in createRendererWebPreferences\(\) that disables webSecurity for file:// renderer windows, allowing authenticated workspace guests to read local… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161556)
- **CVE-2026-140889** CVSS 9.3 CRITICAL - In HCL Digital Experience and HCL Digital Experience Compose, Web Content Manager presentation templates are vulnerable to stored cross-site scripting \(XSS\). - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140889)
- **CVE-2026-157923** CVSS 9.3 CRITICAL - Joomla Extension - templaza.com - Unauthenticated SQL injection in the Date view in TZ Portfolio+ extension 1.0.0-2.7.5 - The char request value of the site Date view was concatenated into a database query without quoti… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-157923)
- **CVE-2026-157948** CVSS 9.3 CRITICAL - Joomla Extension - templaza.com - Unauthenticated SQL injection in the Date view in TZ Portfolio extension 4.0.0-5.0.1 - The char request value of the site Date view was concatenated into a database query without quotin… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-157948)
- **CVE-2026-160357** CVSS 9.3 CRITICAL - The issue involves the HCP metadata query \(MQE Search\) interface. The vulnerability results from the combined exploitation of an authentication bypass and the Apache Solr CoreAdmin functionality, which may allow an unau… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160357)
- **CVE-2026-160777** CVSS 9.3 CRITICAL - HaloPSA prior to 2.250.115, and beta builds prior to 2.264.9, contains an authentication bypass vulnerability in the /api/Tickets endpoint, where setting the Slack import flags \_isimport and \_importtype to slack causes… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160777)
- **CVE-2026-160819** CVSS 9.3 CRITICAL - XWiki Platform is a generic wiki platform. Any user with view right on the page WikiManager.CreateWiki, which includes unauthenticated users by default, can execute arbitrary code on the server with the rights of the au… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160819)
- **CVE-2026-160872** CVSS 9.3 CRITICAL - Little Backup Box through 1.0.0 contains an OS command injection vulnerability in exec\_command\(\) in scripts/cmd.php that allows unauthenticated attackers to run commands via PARAM2. Attackers can inject $\(\) or backtick… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160872)
- **CVE-2026-160873** CVSS 9.3 CRITICAL - PCLink before 5.2.1 contains a missing authentication vulnerability in the /ui/pairing routes that allows unauthenticated attackers to approve their own pairing requests. Attackers who can reach the PCLink port can obta… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160873)
- ...and 25 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-h42g-x9f9-rgvr** CRITICAL - Validator has remote code execution in the checker service through request-supplied schemas (maven:nu.validator:validator, npm:vnu-jar \(fixed 26.12.22\)) - [source](https://github.com/advisories/GHSA-h42g-x9f9-rgvr)
- **GHSA-3rhv-q43w-vpjg** HIGH - Tapflow: Unauthenticated memory exhaustion via POST /api/v1/auth/login: the request body has no size limit (npm:tapflow \(fixed 0.33.0\), npm:@​tapflowio/relay \(fixed 0.33.0\)) - [source](https://github.com/advisories/GHSA-3rhv-q43w-vpjg)
- **GHSA-9q7f-p82q-6r7x** HIGH - Tapflow: Unauthenticated relay crash from a truncated multipart upload (npm:@​tapflowio/relay \(fixed 0.27.1\), npm:tapflow \(fixed 0.27.1\)) - [source](https://github.com/advisories/GHSA-9q7f-p82q-6r7x)
- **GHSA-9qhm-wq3j-j774** HIGH - Forge: Host name check of forge.http ignores the names in subjectAltName (npm:node-forge \(fixed 1.5.0\)) - [source](https://github.com/advisories/GHSA-9qhm-wq3j-j774)
- **GHSA-jpf2-wjmq-x6cf** HIGH - MantisBT: Private Bugnote Files Disclosure via Issue Cloning or Bulk Copying (composer:mantisbt/mantisbt \(fixed 2.29.0\)) - [source](https://github.com/advisories/GHSA-jpf2-wjmq-x6cf)
- **GHSA-q5xr-2c22-5qfr** HIGH - Forge: Certificates can be changed without invalidating their signature through a misplaced "=" in base64 data (npm:node-forge \(fixed 1.4.6\)) - [source](https://github.com/advisories/GHSA-q5xr-2c22-5qfr)
- **GHSA-x376-cmxx-85c7** HIGH - python-arango-async: AQL injection via unsanitized filter field names in find, update\_match, replace\_match and delete\_match (pip:python-arango-async \(fixed 1.2.4\)) - [source](https://github.com/advisories/GHSA-x376-cmxx-85c7)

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
| CISA Known Exploited Vulnerabilities | OK | 3 | catalog 2026.12.28 |
| NVD \(new CVEs\) | OK | 50 | 711 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 17 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 7 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 893 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
