# Security report 2026-12-10

Generated 2026-12-10 20:55 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (10)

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

- **CVE-2026-0342** - Palo Alto Networks PAN-OS - Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-0342)
- **CVE-2026-105519** - Microsoft Windows - Microsoft Windows Improper Resolution of Path Equivalence Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-105519)
- **CVE-2026-131530** - Cisco Secure Email Gateway - Cisco Secure Email Gateway Improper Neutralization of Directives in Dynamically Evaluated Code Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-131530)
- **CVE-2026-136858** - JetBrains TeamCity - JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-136858)
- **CVE-2026-142748** used in ransomware - Microsoft .NET Framework - Microsoft .NET Framework Code Injection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-142748)
- **CVE-2026-144435** - F5 AI Guardrails and Red Team - F5 AI Guardrails and Red Team Server-Side Request Forgery Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144435)
- **CVE-2026-145717** - F5 BIG-IP APM - F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code \('Eval Injection'\) Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145717)
- **CVE-2026-147577** - Fortinet FortiAnalyzer and FortiManager - Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-147577)
- **CVE-2026-23871** - Meta Platforms WhatsApp - Meta Platforms WhatsApp Improper Input Validation Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-23871)
- **CVE-2026-52910** - Linux Kernel - Linux Kernel BPF Reuseport Race Condition Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-52910)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-96785** CVSS 10.0 CRITICAL - MaxKey is a single sign-on and identity and access management \(IAM\) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the mobile number login flow… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-96785)
- **CVE-2026-28333** CVSS 9.9 CRITICAL - SolarWinds Web Help Desk was found to be affected by a remote code execution vulnerability when an injected malicious payload is processed by the application. User authentication is required. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-28333)
- **CVE-2026-63631** CVSS 9.9 CRITICAL - Kubeflow Model Registry provides a central interface for indexing and managing machine learning models, versions, and artifact metadata. Prior to 0.3.11 , the core REST server relies on manifests/kustomize/options/istio… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-63631)
- **CVE-2026-93415** CVSS 9.9 CRITICAL - HAProxy OpenManager is a web-based platform for centrally managing and monitoring HAProxy environments. Prior to 1.8.10, POST /api/agents/script-templates/{platform} in backend/routers/agent.py allows any authenticated… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-93415)
- **CVE-2026-116625** CVSS 9.8 CRITICAL - The LocateAndFilter plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 1.7.1 via the 'locate-anything-marker-symbol' parameter. This is due to missing authentication and no… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-116625)
- **CVE-2026-126961** CVSS 9.8 CRITICAL - Devman OpenCart Google Marketing Tools Extension product\_id\_key Deserialization of Untrusted Data Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected ins… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-126961)
- **CVE-2026-127238** CVSS 9.8 CRITICAL - SolarWinds Web Help Desk was found to be affected by a broken access control vulnerability that may allow an authenticated user to escalate privileges to that of an administrator. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127238)
- **CVE-2026-129842** CVSS 9.8 CRITICAL - Improper neutralization of special elements used in an SQL command \('SQL injection'\) vulnerability in Signum Teknoloji Tanıtım ve Eğitim windesk.fm allows SQL Injection. This issue affects windesk.fm: from 2026-02-27 th… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-129842)
- **CVE-2026-130636** CVSS 9.8 CRITICAL - The Infocob CRM Forms plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 2.7.0 via the persistOneFile function. This is due to missing file-type validation in the persistOn… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-130636)
- **CVE-2026-130807** CVSS 9.8 CRITICAL - Use after free in mod\_ssl in Apache Software Foundation Apache HTTP Server 2.4.17 through 2.4.71 on all platforms allows an unauthenticated client to crash a child process or possibly execute arbitrary code via a TLS pr… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-130807)
- **CVE-2026-133995** CVSS 9.8 CRITICAL - LM Studio MCP Tool Schema Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of LM Studio. Authentication is not required t… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-133995)
- **CVE-2026-137827** CVSS 9.8 CRITICAL - Missing synchronization in mod\_http2 in Apache HTTP Server 2.4.17 through 2.4.71 allows a remote attacker to corrupt heap memory and crash a child process, possibly leading to remote code execution, via concurrent HTTP/… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-137827)
- **CVE-2026-142383** CVSS 9.8 CRITICAL - An improper limitation of a pathname to a restricted directory \('path traversal'\) vulnerability in Fortinet FortiWeb 8.0.2 through 8.0.5, FortiWeb 7.6.5 through 7.6.9, FortiWeb 7.4.10 through 7.4.12, FortiWeb 7.2.12 may… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-142383)
- **CVE-2026-147577** CVSS 9.8 CRITICAL - An improper authentication vulnerability in Fortinet FortiAnalyzer 8.0.1 through 8.0.2, FortiAnalyzer 7.6.8, FortiAnalyzer Cloud 8.0.1 through 8.0.2, FortiAnalyzer Cloud 7.6.8, FortiManager 8.0.1 through 8.0.2, FortiMan… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-147577)
- **CVE-2026-149137** CVSS 9.8 CRITICAL - An improper limitation of a pathname to a restricted directory \('path traversal'\) vulnerability in Fortinet FortiAnalyzer 8.0.0 through 8.0.1, FortiAnalyzer 7.6.0 through 7.6.7, FortiAnalyzer 7.4.0 through 7.4.11, Forti… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149137)
- **CVE-2026-149771** CVSS 9.8 CRITICAL - An authentication bypass vulnerability exists in the bundled Hawtio management console of OpenNMS Meridian and Horizon. The vulnerability affects only installations that have the Hawtio console \(the opennms-webapp-hawti… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149771)
- **CVE-2026-77402** CVSS 9.8 CRITICAL - Spiral Framework is a PHP framework. Prior to 3.13.1 and 3.17.1, the HTTP session component accepts an attacker-controlled sid cookie because Spiral\\Session\\Session::validID\(\) compares the preg\_match\(\) result with \!== f… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-77402)
- **CVE-2026-94302** CVSS 9.8 CRITICAL - The device processes HTTP query parameters that write configuration variables before performing authentication and request routing. Unauthenticated clients can also write configuration through Modbus/TCP and RTU-over-TC… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-94302)
- **CVE-2026-94303** CVSS 9.8 CRITICAL - The firmware update process checks a device-model identifier and an unkeyed MD5 checksum but does not verify a vendor signature. An unauthenticated remote attacker who can deliver an image through the update paths can m… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-94303)
- **CVE-2026-144879** CVSS 9.6 CRITICAL - A critical Remote Code Execution \(RCE\) vulnerability was identified in the server-side template rendering mechanism used by the gadget handler. The application processes .xml files and evaluates user-supplied values wit… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144879)
- **CVE-2026-86004** CVSS 9.6 CRITICAL - ILDIS is an Indonesian Law Documentation Information System for managing legal documents. Prior to 4.17.1, the create, update, and delete actions in frontend/controllers/BeritaController.php allow unauthenticated users… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-86004)
- **CVE-2026-136772** CVSS 9.5 CRITICAL - Joomla Extension - joomboost.com - Unrestricted file upload via grabbed files in JoomGrabber extension 1.0.0-6.1.7 - Grabbed images, attachments, documents, email attachments and DOCman files were saved without restrict… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-136772)
- **CVE-2026-141126** CVSS 9.5 CRITICAL - In Eclipse Hono versions 2.0.0 through 2.7.0, the JDBC based Device Registry does not enforce authentication for its HTTP based Device Registry Management API even when authentication is required by configuration. The r… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141126)
- **CVE-2026-141957** CVSS 9.5 CRITICAL - Joomla Extension - extensionsforjoomla.com - Unauthenticated unrestricted file upload in custom fields in VikAppointments extension 1.0.0-1.7.11 - The file upload custom field in the booking form and the order fields up… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141957)
- **CVE-2026-86048** CVSS 9.5 CRITICAL - Dango is a decentralized perpetual futures exchange. From 0.20.0 until 0.28.0, process\_index\_price\_for\_pair selected the EWMA branch during non-Regular or stale sessions, and compute\_impact\_price used permissionless res… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-86048)
- ...and 54 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-7h2h-f5h3-mjg5** CRITICAL - Enclave: Sandbox escape through host-realm functions behind the membrane in @​enclave-vm/core (npm:@​enclave-vm/core \(fixed 2.19.0\)) - [source](https://github.com/advisories/GHSA-7h2h-f5h3-mjg5)
- **GHSA-hgm3-wq4h-8vvq** CRITICAL - GeoServer: Unauthenticated remote command execution via WFS stored query chain (maven:org.geoserver:gs-main \(fixed 3.0.2\), maven:org.geoserver:gs-main \(fixed 2.28.6\), maven:org.geoserver:gs-main \(fixed 2.27.7\)) - [source](https://github.com/advisories/GHSA-hgm3-wq4h-8vvq)
- **GHSA-jwj7-74jh-p5c4** CRITICAL - CircleCI MCP Server: DNS rebinding allows invocation of MCP tools using the server-held PAT (npm:@​circleci/mcp-server-circleci \(fixed 0.17.0\)) - [source](https://github.com/advisories/GHSA-jwj7-74jh-p5c4)
- **GHSA-m9x7-h9px-p447** CRITICAL - CircleCI MCP Server: Unauthenticated command injection in run\_evaluation\_tests leads to RCE in the CircleCI runner (npm:@​circleci/mcp-server-circleci \(fixed 0.16.1\)) - [source](https://github.com/advisories/GHSA-m9x7-h9px-p447)
- **GHSA-3hmc-phch-vq53** HIGH - d9: Directus Vulnerable to Unauthenticated Denial of Service via GraphQL Alias Amplification of Expensive Health Check Resolver (npm:@​wbce-d9/api \(fixed 12.7.3\), npm:@​wbce-d9/directus9 \(fixed 12.0.25\)) - [source](https://github.com/advisories/GHSA-3hmc-phch-vq53)
- **GHSA-3pfc-79r8-p8r7** HIGH - Ray Data read\_numpy deserialization of untrusted data via hardcoded allow\_pickle=True (pip:ray \(fixed 2.57.0\)) - [source](https://github.com/advisories/GHSA-3pfc-79r8-p8r7)
- **GHSA-55vq-g34m-xp8f** HIGH - imgproxy: custom BMP loader heap buffer overflow causes remote process crash (go:github.com/imgproxy/imgproxy/v4 \(fixed 4.0.12\)) - [source](https://github.com/advisories/GHSA-55vq-g34m-xp8f)
- **GHSA-8hwc-9vw4-p6q9** HIGH - Hermes Agent Messaging gateway: any allowed chat user could run host shell commands through /goal gate add (pip:hermes-agent \(fixed 0.21.1\)) - [source](https://github.com/advisories/GHSA-8hwc-9vw4-p6q9)
- **GHSA-h939-v5pf-p5xq** HIGH - Saulx Utils: Prototype pollution possible in deepMerge and deepMergeArrays (npm:@​saulx/utils \(fixed 6.7.3\)) - [source](https://github.com/advisories/GHSA-h939-v5pf-p5xq)
- **GHSA-j3v4-xfqw-7r96** HIGH - Enclave: The host process can crash on Node.js 24 when scripts are run repeatedly with @​enclave-vm/core (npm:@​enclave-vm/core \(fixed 2.19.0\)) - [source](https://github.com/advisories/GHSA-j3v4-xfqw-7r96)
- **GHSA-q786-2x7v-hqmc** HIGH - ContractCase: Unauthenticated Local gRPC Plugin Load RCE via Unsanitized dynamic import\(\) (npm:@​contract-case/case-connector \(fixed 0.30.0\), maven:io.contract-testing.contractcase:contract-case \(fixed 0.30.0\)) - [source](https://github.com/advisories/GHSA-q786-2x7v-hqmc)

## Node.js releases in window

- **node 27.0.0-alpha.0.3.0** - Node.js 27.0.0-alpha.0.3.0 released - **watching: node.js** - [source](https://nodejs.org/en/blog/vulnerability)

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
| CISA Known Exploited Vulnerabilities | OK | 10 | catalog 2026.12.10 |
| NVD \(new CVEs\) | OK | 79 | 956 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 81 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 11 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 1 | 890 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
