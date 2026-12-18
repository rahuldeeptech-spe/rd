# Security report 2026-12-18

Generated 2026-12-18 11:22 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (12)

- **CVE-2026-150630** CVSS 9.2 CRITICAL - PHP Apache module memory corruption after an included script is aborted. PHP running as an Apache module \(apache2handler\) continues executing a script after a PHP script that it included through virtual\(\) or a server-si… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150630)
- **CVE-2026-151113** CVSS 9.2 CRITICAL - PHP Apache module use-after-free during internal redirects. PHP running as an Apache module \(apache2handler\) can start and shut down a second PHP request when Apache internally redirects a request that PHP is still hand… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151113)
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

- **CVE-2026-133146** - Ping Identity PingAM - Ping Identity PingAM Incomplete List of Disallowed Inputs Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-133146)
- **CVE-2026-151754** - Barracuda Networks Email Security Gateway \(ESG\) - Barracuda Email Security Gateway OS Command Injection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151754)
- **CVE-2026-154269** - Drupal Core - Drupal Core Missing Authorization Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154269)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-150630** CVSS 9.2 CRITICAL - PHP Apache module memory corruption after an included script is aborted. PHP running as an Apache module \(apache2handler\) continues executing a script after a PHP script that it included through virtual\(\) or a server-si… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150630)
- **CVE-2026-151113** CVSS 9.2 CRITICAL - PHP Apache module use-after-free during internal redirects. PHP running as an Apache module \(apache2handler\) can start and shut down a second PHP request when Apache internally redirects a request that PHP is still hand… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151113)
- **CVE-2026-116373** CVSS 10.0 CRITICAL - A remote attacker who can connect to spamd can cause a denial of service in SpamAssassin's spamd daemon, when it runs with SSL enabled, by opening SSL connections to it. This issue affects Apache SpamAssassin: before 4.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-116373)
- **CVE-2026-152461** CVSS 10.0 CRITICAL - Unrestricted Upload of File with Dangerous Type vulnerability in HustleWP Ultra Addons for Contact Form 7 Pro ultimate-addons-for-contact-form-7-pro allows Upload a Web Shell to a Web Server.This issue affects Ultra Add… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152461)
- **CVE-2026-119314** CVSS 9.9 CRITICAL - A command injection vulnerability exists in the AD Events Listener of Tenable Identity Exposure on-premises versions 3.93.5 and earlier and 3.77.17 and earlier. An authenticated, remote attacker could execute arbitrary… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-119314)
- **CVE-2026-119541** CVSS 9.9 CRITICAL - IBM Content Cortex 26.0.0.0 and 26.0.1.0 could allow a remote authenticated attacker to execute arbitrary code due to improper control of code generation. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-119541)
- **CVE-2026-131888** CVSS 9.9 CRITICAL - An SQL injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in a vulnerability analysis filter. The injected SQL runs with elevated database privileges, so an authenticated, remote user wit… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-131888)
- **CVE-2026-149932** CVSS 9.9 CRITICAL - TPDIN-SC48-20 V3 switch board firmware versions prior to 3.2.0 are vulnerable to missing authentication on administrative functions, which could allow an unauthenticated network attacker to control physical relays, rest… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149932)
- **CVE-2026-149933** CVSS 9.9 CRITICAL - TPDIN-SC48-20 V3 switch board firmware versions prior to 3.2.0 are vulnerable to improper verification of firmware update authenticity, relying only on checksum and hash values rather than a cryptographic signature, whi… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149933)
- **CVE-2026-149934** CVSS 9.9 CRITICAL - TPDIN-SC48-20 V3 switch board firmware versions prior to 3.2.0 use hard-coded credentials for Telnet and SNMP access. Telnet is enabled by default, SNMP cannot be disabled, and the factory values are reapplied on a fact… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149934)
- **CVE-2026-154142** CVSS 9.9 CRITICAL - Incorrect Authorization vulnerability in HAVELSAN A.Ş. Liman MYS allows Accessing Functionality Not Properly Constrained by ACLs. This issue affects Liman MYS: from 2.3.5-1136 before 2.3.7. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154142)
- **CVE-2026-154890** CVSS 9.9 CRITICAL - A privilege escalation flaw was found in Operator Lifecycle Manager v0 \(OLMv0\) role aggregation as utilized by OpenShift Data Foundation. OLMv0 automatically aggregates permissions for operator-owned custom resources in… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154890)
- **CVE-2026-154903** CVSS 9.9 CRITICAL - A flaw was found in the Red Hat eBPF Manager Operator \(bpfman\). When the operator is installed through Operator Lifecycle Manager \(OLM\) v0 on clusters with role aggregation enabled, a user holding namespace-scoped edit… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154903)
- **CVE-2026-155066** CVSS 9.9 CRITICAL - Source review identified potential unauthorized hardware and managed-cluster actions in ORAN O2 IMS. Tenant-created AllocatedNode references can select a BareMetalHost in another namespace, with deletion potentially pow… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155066)
- **CVE-2026-155139** CVSS 9.9 CRITICAL - Source review identified potential node compromise through Kernel Module Management's BootModuleConfig resources. A tenant-supplied MachineConfig, pool and worker image can cause the operator to change cluster-scoped bo… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155139)
- **CVE-2026-74910** CVSS 9.9 CRITICAL - An unauthenticated remote code execution is possible in RackTables due to a combination of two weaknesses in the installer. One contributing weakness is that the function init\_config\(\) stores user-provided MySQL/MariaDB… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-74910)
- **CVE-2026-110683** CVSS 9.8 CRITICAL - The RSVPMaker plugin for WordPress is vulnerable to unauthorized modification of data that can lead to privilege escalation due to a missing capability check in all versions up to, and including, 12.3.7 This makes it po… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-110683)
- **CVE-2026-125148** CVSS 9.8 CRITICAL - Authentication bypass by spoofing in Microsoft Purview allows an unauthorized attacker to elevate privileges over a network. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-125148)
- **CVE-2026-138228** CVSS 9.8 CRITICAL - A remote attacker can use SpamAssassin to flood DNS blocklists and other name servers with queries by sending a crafted message. This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3. Users are recommended to… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138228)
- **CVE-2026-138352** CVSS 9.8 CRITICAL - In Apache Pinot versions 1.2.0 through 1.6.0 inclusive, the Protobuf codegen decoder allowed a realtime table configuration to select a Java JAR from a location writable by an untrusted party. A caller able to configure… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138352)
- **CVE-2026-143945** CVSS 9.8 CRITICAL - A use-after-free in the JSON parser of V8, the JavaScript engine bundled with Node.js, lets malformed input corrupt process memory. When JSON.parse\(\) rejects certain deeply nested, malformed documents, the iterative par… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-143945)
- **CVE-2026-147383** CVSS 9.8 CRITICAL - A flaw was found in Wasmtime's Cranelift code generator. A remote attacker can exploit this vulnerability by providing a WebAssembly \(Wasm\) module containing unusually large function frames, which causes offset calculat… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-147383)
- **CVE-2026-147386** CVSS 9.8 CRITICAL - A flaw was found in Wasmtime's Cranelift code generator component. An attacker could exploit an overflow vulnerability in jump offset calculations when processing code near extreme memory boundaries. This flaw allows an… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-147386)
- **CVE-2026-149288** CVSS 9.8 CRITICAL - A CLI command authorization RBAC vulnerability was discovered in Nokia SR Linux in versions earlier than 26.7.3, 25.10.6 and 24.10.9. SR Linux has several commands which are only available in the CLI. An authenticated u… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149288)
- **CVE-2026-150834** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in WPZOOM Social Icons Widget &amp; Block by WPZOOM social-icons-widget-by-wpzoom allows Object Injection.This issue affects Social Icons Widget &amp; Block by WPZOOM: from n/a th… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150834)
- ...and 66 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-w8m6-r35w-9xrq** HIGH - baserCMS Admin API SQL injection via unvalidated query conditions (composer:baserproject/basercms \(fixed 5.2.10\)) - [source](https://github.com/advisories/GHSA-w8m6-r35w-9xrq)

## Node.js releases in window

- **node 27.0.0-alpha.0.4.0** - Node.js 27.0.0-alpha.0.4.0 released - **watching: node.js** - [source](https://nodejs.org/en/blog/vulnerability)
- **node 26.15.1** - Node.js 26.15.1 released - **watching: node.js** - [source](https://nodejs.org/en/blog/vulnerability)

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
| CISA Known Exploited Vulnerabilities | OK | 3 | catalog 2026.12.17 |
| NVD \(new CVEs\) | OK | 91 | 1081 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 52 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 1 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 2 | 892 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
