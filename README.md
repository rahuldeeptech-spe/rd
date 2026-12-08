# Security report 2026-12-08

Generated 2026-12-08 16:46 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (10)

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

- **CVE-2026-145693** - Microsoft Exchange Server - Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation \(Cross-site Scripting\) Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145693)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-120164** CVSS 10.0 CRITICAL - SAP Kyma API Gateway does not correctly enforce authorization rules when certain routing configurations overlap. An unauthenticated attacker could send specially crafted requests to reach protected functionality that sh… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-120164)
- **CVE-2026-120171** CVSS 10.0 CRITICAL - A configuration issue in affected SAP Commerce Cloud deployments resulted in unintended external access to a component within the environment. An unauthenticated attacker could use this access to perform unauthorized op… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-120171)
- **CVE-2026-126124** CVSS 10.0 CRITICAL - Deserialization of untrusted data in Ivanti IT Service Management before version 2026.3.1.3, and Ivanti IT Service Management \(On-Prem\) before version 2025.3 Nov 2026 Security Patch, 2025.4 Nov 2026 Security Patch, 2026… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-126124)
- **CVE-2026-129558** CVSS 10.0 CRITICAL - Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-129558)
- **CVE-2026-129559** CVSS 10.0 CRITICAL - Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-129559)
- **CVE-2026-129560** CVSS 10.0 CRITICAL - External Control of File Name or Path Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-129560)
- **CVE-2026-129561** CVSS 10.0 CRITICAL - SQL Injection Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-5… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-129561)
- **CVE-2026-146998** CVSS 10.0 CRITICAL - MISP delegates JSON encoding to the simdjson\_plus PHP extension \(version 1.0.0\) when it is installed. That extension's encoder contains a buffer overflow: it writes past its allocated buffer when encoding certain double… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146998)
- **CVE-2026-96783** CVSS 10.0 CRITICAL - MaxKey is a single sign-on and identity and access management \(IAM\) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. In 4.1.12 and earlier, the official MaxKey im… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-96783)
- **CVE-2026-96784** CVSS 10.0 CRITICAL - MaxKey is a single sign-on and identity and access management \(IAM\) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the passkey registration inte… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-96784)
- **CVE-2026-97388** CVSS 10.0 CRITICAL - The Syliud PayPal Plugin is the Sylius Core Team’s plugin for the PayPal Commerce Platform. Prior to 1.7.9 and 2.0.11, the unauthenticated refund webhook POST /paypal-webhook/api/, route sylius\_paypal\_webhook\_refund\_ord… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-97388)
- **CVE-2026-107473** CVSS 9.9 CRITICAL - Server-Side Request Forgery Vulnerability in JP1/Integrated Management 3 - Manager and JP1/Integrated Management 2 - Manager. This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Int… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-107473)
- **CVE-2026-114765** CVSS 9.9 CRITICAL - Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder. This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 02-02 before… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-114765)
- **CVE-2026-133354** CVSS 9.9 CRITICAL - A privilege escalation flaw was found in OpenShift Operator Lifecycle Manager \(OLMv0\). When a ClusterServiceVersion lists a custom resource definition under customresourcedefinitions.owned, OLM generates a ClusterRole g… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-133354)
- **CVE-2026-145737** CVSS 9.9 CRITICAL - In Solace Event Brokers before 10.26.11.15216, a stack-based buffer overflow in the SMF XA transaction control request parser in the message engine allows remote attackers to execute arbitrary code within the message en… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145737)
- **CVE-2026-76112** CVSS 9.9 CRITICAL - Dell ObjectScale, versions prior to ObjectScale 4.4.0.2, contains an Improper Authentication vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Unautho… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-76112)
- **CVE-2026-107438** CVSS 9.8 CRITICAL - OS Command Injection Vulnerability in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management - Manager. This issue affects JP1/Integrated Management 3 - Manager: from… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-107438)
- **CVE-2026-107439** CVSS 9.8 CRITICAL - Path Traversal Vulnerability in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management - Manager. This issue affects JP1/Integrated Management 3 - Manager: from 13-00… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-107439)
- **CVE-2026-110386** CVSS 9.8 CRITICAL - Heap-based Buffer Overflow Vulnerability in JP1/SNMP System Observer - Agent for Process. This issue affects JP1/SNMP System Observer - Agent for Process: from 11-00 before 12-00-03. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-110386)
- **CVE-2026-110387** CVSS 9.8 CRITICAL - Improper Validation of Specified Quantity in Input Vulnerability in JP1/File Transmission Server/FTP. This issue affects JP1/File Transmission Server/FTP: from 11-00 before 13-00-06. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-110387)
- **CVE-2026-110388** CVSS 9.8 CRITICAL - Path Traversal Vulnerability in JP1/File Transmission Server/FTP. This issue affects JP1/File Transmission Server/FTP: from 11-00 before 13-00-06. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-110388)
- **CVE-2026-110389** CVSS 9.8 CRITICAL - Stack-based Buffer Overflow Vulnerability in JP1/SNMP System Observer. This issue affects JP1/SNMP System Observer: from 11-00 before 13-00-03. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-110389)
- **CVE-2026-114747** CVSS 9.8 CRITICAL - Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder. This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 04-00 before… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-114747)
- **CVE-2026-114748** CVSS 9.8 CRITICAL - Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder. This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 04-00 before… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-114748)
- **CVE-2026-114771** CVSS 9.8 CRITICAL - Authentication Bypass Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder. This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 02-01 befor… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-114771)
- ...and 63 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-h9jm-vfr6-ppcp** CRITICAL - Versity Gateway: Pre-auth LDAP filter injection via access-key-id allows blind extraction of user secret keys (go:github.com/versity/versitygw \(fixed 1.7.0\)) - [source](https://github.com/advisories/GHSA-h9jm-vfr6-ppcp)
- **GHSA-rh46-vc3j-w2w3** CRITICAL - OpenBao - Internal Operation Dispatching Leads to Token Creation (go:github.com/openbao/openbao, go:github.com/openbao/openbao/v2 \(fixed 2.6.2\)) - [source](https://github.com/advisories/GHSA-rh46-vc3j-w2w3)
- **GHSA-2756-j7rr-9464** HIGH - unzipper: Zip Slip Arbitrary File Write via Sibling-Prefix Path Validation Bypass (npm:unzipper \(fixed 0.12.4\)) - [source](https://github.com/advisories/GHSA-2756-j7rr-9464)
- **GHSA-374v-j3m9-frpm** HIGH - phonenumbers: Remote panic in Parse\(\) via crafted RFC3966 input with \`tel:\` after \`;phone-context=\` (go:github.com/nyaruka/phonenumbers \(fixed 1.8.1\), go:github.com/nyaruka/phonenumbers/v2 \(fixed 2.0.4\)) - [source](https://github.com/advisories/GHSA-374v-j3m9-frpm)
- **GHSA-4j3m-92w4-89g3** HIGH - Versity Gateway: CopyObject/UploadPartCopy object-key path traversal (go:github.com/versity/versitygw \(fixed 1.7.0\)) - [source](https://github.com/advisories/GHSA-4j3m-92w4-89g3)
- **GHSA-5r4m-2pw8-7gvw** HIGH - express-restify-mongoose: NoSQL injection via unfiltered $where/$function/$accumulator in user-supplied query parameter (npm:express-restify-mongoose \(fixed 9.0.13\)) - [source](https://github.com/advisories/GHSA-5r4m-2pw8-7gvw)
- **GHSA-647v-fx48-f595** HIGH - whatsapp-api-js: Pre-auth Unbounded Webhook Body Buffering DoS (npm:whatsapp-api-js \(fixed 6.2.2\)) - [source](https://github.com/advisories/GHSA-647v-fx48-f595)
- **GHSA-7fcv-4hr6-54fw** HIGH - Mobile Next: HTTP server mode is reachable from the network without authentication (npm:@​mobilenext/mobile-mcp \(fixed 0.0.51\)) - [source](https://github.com/advisories/GHSA-7fcv-4hr6-54fw)
- **GHSA-c57w-9q2x-54pc** HIGH - Morgan: Path traversal via attacker-controlled filenames and URLs from a package index (pip:morgan \(fixed 0.15.0\)) - [source](https://github.com/advisories/GHSA-c57w-9q2x-54pc)
- **GHSA-grm3-hcqf-hm28** HIGH - EverOS: Path traversal in the knowledge document upload via unvalidated filename (pip:everos \(fixed 1.1.4\), pip:everos \(fixed 1.2.1\)) - [source](https://github.com/advisories/GHSA-grm3-hcqf-hm28)
- **GHSA-qvr7-q37g-v896** HIGH - d9: Directus Has a Missing Cross-Origin Opener Policy (npm:@​wbce-d9/api \(fixed 12.5.11\)) - [source](https://github.com/advisories/GHSA-qvr7-q37g-v896)
- **GHSA-x88r-fhx7-52h6** HIGH - Nextcloud MCP Server: Unauthenticated cross-user scope tampering &amp; disclosure on the user-management API \(\`/users/{id}/scopes\` &amp; \`/access\`\) (pip:nextcloud-mcp-server \(fixed 0.126.4\)) - [source](https://github.com/advisories/GHSA-x88r-fhx7-52h6)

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
| CISA Known Exploited Vulnerabilities | OK | 1 | catalog 2026.12.07 |
| NVD \(new CVEs\) | OK | 88 | 854 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 24 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 12 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 886 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
