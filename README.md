# Security report 2026-12-16

Generated 2026-12-16 01:14 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (11)

- **CVE-2026-149917** CVSS 9.2 CRITICAL - The PHP file generator of the extension writes the request URI, response header values and the page content into the generated PHP cache files without proper encoding. If the setting sendCacheControlHeaderRedirectAfterC… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149917)
- **go 1.26** - REVIEW: upstream go 1.26 is 1.26.12, advisories.tsv is reviewed up to 1.26.10. Read the release notes for new security fixes and update the rules. - **watching: go**
- **go 1.27** - REVIEW: upstream go 1.27 is 1.27.5, advisories.tsv is reviewed up to 1.27.3. Read the release notes for new security fixes and update the rules. - **watching: go**
- **node 22** - REVIEW: upstream node 22 is 22.24.0, advisories.tsv is reviewed up to 22.23.4 and upstream marks it a security release. Read the release notes for new security fixes and update the rules. - **watching: node**
- **node 24** - REVIEW: upstream node 24 is 24.24.0, advisories.tsv is reviewed up to 24.22.1 and upstream marks it a security release. Read the release notes for new security fixes and update the rules. - **watching: node**
- **node 26** - REVIEW: upstream node 26 is 26.15.0, advisories.tsv is reviewed up to 26.12.1 and upstream marks it a security release. Read the release notes for new security fixes and update the rules. - **watching: node**
- **php 8.2** - REVIEW: upstream php 8.2 is 8.2.36, advisories.tsv is reviewed up to 8.2.35. Read the release notes for new security fixes and update the rules. - **watching: php**
- **php 8.3** - REVIEW: upstream php 8.3 is 8.3.37, advisories.tsv is reviewed up to 8.3.36. Read the release notes for new security fixes and update the rules. - **watching: php**
- **php 8.4** - REVIEW: upstream php 8.4 is 8.4.28, advisories.tsv is reviewed up to 8.4.27. Read the release notes for new security fixes and update the rules. - **watching: php**
- **php 8.5** - REVIEW: upstream php 8.5 is 8.5.13, advisories.tsv is reviewed up to 8.5.12. Read the release notes for new security fixes and update the rules. - **watching: php**
- **node 27** - REVIEW: new node branch 27 exists upstream but advisories.tsv has no rule for it \(it falls back to the 'newer' rule\). - **watching: node**

## Actively exploited (CISA KEV, added in window)

- **CVE-2026-123903** - Broadcom VMware vCenter Server - Broadcom VMware vCenter Server Improper Authentication Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-123903)
- **CVE-2026-142119** - ONLYOFFICE Workspace - ONLYOFFICE Workspace Insufficient Verification of Data Authenticity Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-142119)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-149917** CVSS 9.2 CRITICAL - The PHP file generator of the extension writes the request URI, response header values and the page content into the generated PHP cache files without proper encoding. If the setting sendCacheControlHeaderRedirectAfterC… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149917)
- **CVE-2025-33021** CVSS 10.0 CRITICAL - An input validation vulnerability was discovered in ZTS' CLI and SFTP Log Services. The vulnerability could potentially lead to remote code execution. Deployments based on Istio are not affected by the vulnerability. - [source](https://nvd.nist.gov/vuln/detail/CVE-2025-33021)
- **CVE-2026-149353** CVSS 10.0 CRITICAL - The alternative login for the factory reset accepts a fixed response outside the reset window. An unauthenticated attacker who reaches the management port deletes all management accounts, after which a default SUPER\_ADM… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149353)
- **CVE-2026-152979** CVSS 10.0 CRITICAL - mcp-atlassian from 0.22.0 before 0.23.1 contains an authentication bypass vulnerability that allows unauthenticated attackers to execute tools because UserTokenMiddleware never matches the /sse and /messages paths under… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152979)
- **CVE-2026-77126** CVSS 10.0 CRITICAL - Use of Externally-Controlled Format String vulnerability in RTI Connext Professional \(Web Integration Service\) allows Format String Injection. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.3… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-77126)
- **CVE-2026-102440** CVSS 9.9 CRITICAL - An out-of-bounds write vulnerability \(CWE-787\) in the Matter bridge service of the Bosch Smart Home Controller II \(BSHC2\) firmware versions 10.21 before 10.37.6721-6215 allows an attacker on the same local network to ex… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-102440)
- **CVE-2026-127430** CVSS 9.9 CRITICAL - Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware \(component: Messaging Enabler\). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.0.0. Easily exploitable vulnerability all… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127430)
- **CVE-2026-127470** CVSS 9.9 CRITICAL - Vulnerability in the Oracle Forms product of Oracle Fusion Middleware \(component: Forms Services, C/S, Charmode\). Supported versions that are affected are 12.2.1.19.0 and 14.1.2.0.0. Easily exploitable vulnerability all… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127470)
- **CVE-2026-127506** CVSS 9.9 CRITICAL - Vulnerability in the Oracle Text component of Oracle Database Server. Supported versions that are affected are 19.3-19.33, 21.3-21.24 and 23.4.0-23.26.4. Easily exploitable vulnerability allows low privileged attacker h… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127506)
- **CVE-2026-127583** CVSS 9.9 CRITICAL - Vulnerability in the Oracle Hyperion Calculation Manager product of Oracle Hyperion \(component: Rules\). The supported version that is affected is 11.2.26. Easily exploitable vulnerability allows low privileged attacker… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127583)
- **CVE-2026-149352** CVSS 9.9 CRITICAL - An enrolled client system passes an XPath filter that the connector evaluates with document access enabled. Through it the client reads the management key store from an internal service that requires no authentication a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149352)
- **CVE-2026-152697** CVSS 9.9 CRITICAL - A privilege escalation flaw was found in the Compliance Operator. A user with permission to create or modify certain Compliance Operator custom resources in a namespace watched by the operator can cause it to perform cl… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152697)
- **CVE-2026-120523** CVSS 9.8 CRITICAL - The UserPro - Community and User Profile WordPress Plugin plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 5.1.17 via the \`form\_role\` parameter of the \`wp\_ajax\_nopriv\_user… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-120523)
- **CVE-2026-127438** CVSS 9.8 CRITICAL - Vulnerability in the Oracle Managed File Transfer product of Oracle Fusion Middleware \(component: MFT Runtime Server\). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.0.0. Easily exploitable vulnerability… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127438)
- **CVE-2026-127448** CVSS 9.8 CRITICAL - Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware \(component: OID LDAP Server\). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.1.0. Easily exploitable vulnerability allow… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127448)
- **CVE-2026-127451** CVSS 9.8 CRITICAL - Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware \(component: OID LDAP Server\). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.1.0. Easily exploitable vulnerability allow… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127451)
- **CVE-2026-127454** CVSS 9.8 CRITICAL - Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware \(component: OID LDAP Server\). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.1.0. Easily exploitable vulnerability allow… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127454)
- **CVE-2026-127463** CVSS 9.8 CRITICAL - Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware \(component: OID LDAP Server\). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.1.0. Easily exploitable vulnerability allow… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127463)
- **CVE-2026-127468** CVSS 9.8 CRITICAL - Vulnerability in the Oracle Forms product of Oracle Fusion Middleware \(component: Forms Services, C/S, Charmode\). Supported versions that are affected are 12.2.1.19.0 and 14.1.2.0.0. Easily exploitable vulnerability all… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127468)
- **CVE-2026-127507** CVSS 9.8 CRITICAL - Vulnerability in the XML Database component of Oracle Database Server. Supported versions that are affected are 19.3-19.32, 21.3-21.24 and 23.4.0-23.26.3. Easily exploitable vulnerability allows unauthenticated attacker… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127507)
- **CVE-2026-129701** CVSS 9.8 CRITICAL - Improper Verification of Cryptographic Signature vulnerability in the encrypted JWT support of Apache Grails Spring Security REST from 7.0.0-M4 through 7.0.17, from 7.1.0 through 7.1.7, from 7.2.0 through 7.2.4, and fro… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-129701)
- **CVE-2026-133315** CVSS 9.8 CRITICAL - NVIDIA Cosmos for Linux contains a vulnerability where an attacker could cause a deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, data tampering, information di… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-133315)
- **CVE-2026-83529** CVSS 9.8 CRITICAL - The Front End Users plugin for WordPress is vulnerable to privilege escalation via account takeover in all versions up to, and including, 3.2.35 This is due to the plugin not properly validating a user's identity prior… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-83529)
- **CVE-2026-127227** CVSS 9.6 CRITICAL - A flaw was found in Keycloak. When completing an identity provider broker login flow, Keycloak records that the flow was finished in the authentication session without tracking which user completed it. A remote attacker… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127227)
- **CVE-2026-127434** CVSS 9.6 CRITICAL - Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware \(component: Human Workflow\). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.0.0. Easily exploitable vulne… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127434)
- ...and 44 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-3jf7-33vc-hgf4** HIGH - network-ai: APSAdapter fail-open signature verification enables privilege escalation (npm:network-ai \(fixed 5.13.4\)) - [source](https://github.com/advisories/GHSA-3jf7-33vc-hgf4)
- **GHSA-9q2g-22gh-hmgg** HIGH - Coder VS Code extension allowed workspace settings to trigger command execution (npm:coder.coder-remote \(fixed 1.14.6\)) - [source](https://github.com/advisories/GHSA-9q2g-22gh-hmgg)

## Node.js releases in window

No Node.js release in the window.

## Tracked versions (upstream latest vs advisories.tsv)

| Runtime | Branch | Upstream latest | advisories.tsv fixed | Reviewed up to |
|---|---|---|---|---|
| go | 1.26 | 1.26.12 | 1.26.10 | - |
| go | 1.27 | 1.27.5 | 1.27.3 | - |
| node | 22 | 22.24.0 | 22.23.4 | - |
| node | 24 | 24.24.0 | 24.22.1 | - |
| node | 26 | 26.15.0 | 26.12.1 | - |
| node | 27 | 27.0.0-alpha.0.3.0 | - | - |
| php | 8.2 | 8.2.36 | 8.2.35 | - |
| php | 8.3 | 8.3.37 | 8.3.36 | - |
| php | 8.4 | 8.4.28 | 8.4.27 | - |
| php | 8.5 | 8.5.13 | 8.5.12 | - |

## Sources

| Source | Status | Items | Note |
|---|---|---|---|
| CISA Known Exploited Vulnerabilities | OK | 2 | catalog 2026.12.15 |
| NVD \(new CVEs\) | OK | 69 | 1091 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 38 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 2 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 890 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
