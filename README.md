# Security report 2026-12-14

Generated 2026-12-14 22:44 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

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

No new entries in the window.

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-13403** CVSS 10.0 CRITICAL - An unauthenticated user executes arbitrary commands on the Trellix HX Console 10.0.5, it exposes a PDF generation endpoint and that can be accessed without authentication by supplying an arbitrary code query parameter w… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-13403)
- **CVE-2026-151681** CVSS 9.9 CRITICAL - Source review identified potential unauthorized operator installation in Automation Portal Operator. A tenant-created portal resource can cause a Subscription in openshift-operators or a cluster-scoped ClusterExtension… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151681)
- **CVE-2026-132473** CVSS 9.8 CRITICAL - A path handling issue was addressed with improved validation. This issue is fixed in macOS Golden Gate 27.3. A remote attacker may be able to cause arbitrary code execution. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-132473)
- **CVE-2026-135912** CVSS 9.8 CRITICAL - Apache CXF’s JMS transport refuses inbound ObjectMessages unless allowObjectMessages is enabled, but it always read inbound StreamMessages with StreamMessage.readObject\(\). With JMS providers whose StreamMessage implemen… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-135912)
- **CVE-2026-145393** CVSS 9.8 CRITICAL - A validation issue was addressed with improved input sanitization. This issue is fixed in macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4. A remote user may cause an unexpected app termination or arbitr… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145393)
- **CVE-2026-115487** CVSS 9.5 CRITICAL - Missing authentication for critical function in Google MCP Toolbox \(genai-toolbox\) versions 0.26.0 through 1.14.0 allows unauthenticated remote attackers to execute privileged tools and modify downstream Google Cloud re… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-115487)
- **CVE-2026-151641** CVSS 9.4 CRITICAL - ToolJet before 4.0.11-lts contains an sql injection vulnerability that allows builder accounts to execute SQL as the ToolJet Database admin by injecting unescaped join and column default values. Attackers can inject SQL… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151641)
- **CVE-2026-151911** CVSS 9.4 CRITICAL - BaaRai ARTEX before 0.7.1 contains an indirect prompt injection vulnerability that allows malicious scanned websites to execute shell commands by embedding instructions fetched via WebFetch. Attackers can run commands a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151911)
- **CVE-2026-121015** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in Shiptimize Shiptimize for WooCommerce shiptimize-for-woocommerce allows Blind SQL Injection.This issue affects Shipti… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-121015)
- **CVE-2026-150126** CVSS 9.3 CRITICAL - Authorization bypass through a user-controlled bucket name in the Edge CV Portal in AWS Defect Detection Application before commit d02a182b might allow an authenticated remote user to read and write objects in Amazon S3… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150126)
- **CVE-2026-150291** CVSS 9.3 CRITICAL - Reliance on a user-modifiable identity attribute in a security decision in the Edge CV Portal in AWS Defect Detection Application, on deployments where portal role registry enforcement is not enabled, might allow an aut… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150291)
- **CVE-2026-150795** CVSS 9.3 CRITICAL - A vulnerability was found in TOTOLINK A950RG 4.1.2cu.5204\_B20210112/4.1.2cu.5268\_B20221104. This affects an unknown function of the file /bin/cste\_sub. The manipulation results in stack-based buffer overflow. The attack… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150795)
- **CVE-2026-151104** CVSS 9.3 CRITICAL - A security vulnerability has been detected in Fanvil i16S up to 2.12.19. This affects an unknown part of the file /customer/bin/I10V of the component Diagnostic Endpoint. Such manipulation leads to os command injection.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151104)
- **CVE-2026-151105** CVSS 9.3 CRITICAL - A vulnerability was detected in Fanvil V64 up to 2.12.17.7/2.12.26.1. This vulnerability affects unknown code of the component XGUI Embedded Web Server. Performing a manipulation results in os command injection. The att… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151105)
- **CVE-2026-151106** CVSS 9.3 CRITICAL - A flaw has been found in BlackVue K970X Plus 1.003. This issue affects the function main of the file /res/System/www/blackvue\_log.cgi of the component Boa CGI. Executing a manipulation of the argument path can lead to s… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151106)
- **CVE-2026-151108** CVSS 9.3 CRITICAL - A vulnerability was found in MSI Gaming App 6.2.0.98. The affected element is an unknown function in the library WinRing0x64.sys of the component WinRing0 Kernel Driver. The manipulation results in incorrect privilege a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151108)
- **CVE-2026-151116** CVSS 9.3 CRITICAL - A flaw has been found in TRENDnet TEW-635BRM up to 20261115. Affected by this vulnerability is an unknown functionality of the component mini\_httpd. Executing a manipulation can lead to out-of-bounds write. It is possib… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151116)
- **CVE-2026-151118** CVSS 9.3 CRITICAL - A vulnerability was found in TRENDnet TEW-635BRM up to 20261115. This affects the function addPortForward/delPortForward of the file /usr/sbin/upnpd. The manipulation of the argument NewInternalClient/NewProtocol/NewRem… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151118)
- **CVE-2026-151154** CVSS 9.3 CRITICAL - FusionPBX through 5.6.5 contains an OS command injection vulnerability in the inbound fax hangup hook hangup\_rx.lua that allows unauthenticated remote attackers to execute commands via a crafted caller ID name. Attacker… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151154)
- **CVE-2026-151156** CVSS 9.3 CRITICAL - A security vulnerability has been detected in Ruijie ReyeeOS 2.248. Impacted is an unknown function of the component Easydisc SON EasyDiscovery Discovery Daemon. Such manipulation of the argument networkId leads to os c… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151156)
- **CVE-2026-151302** CVSS 9.3 CRITICAL - A vulnerability was identified in Tenda W18E 16.01.0.23\(5258\). This issue affects some unknown processing of the component httpd. The manipulation of the argument logoUrl leads to os command injection. The attack may be… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151302)
- **CVE-2026-151563** CVSS 9.3 CRITICAL - XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be installed manually; only instances where it is installed are affected. Any user, including guests, can… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151563)
- **CVE-2026-151883** CVSS 9.3 CRITICAL - BaaRai ARTEX before 0.7.2 contains a time-of-check time-of-use race condition in the workspace file API that allows untrusted agents to reach denied platform-internal directories by swapping a file for a symlink after t… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151883)
- **CVE-2026-151906** CVSS 9.3 CRITICAL - BaaRai ARTEX before 0.7.2 fails to bind stored HTTP custom-tool secret headers and request bodies to a fixed canonical origin, allowing attackers to exfiltrate them via URL authority substitution or redirects. Attackers… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151906)
- **CVE-2026-151915** CVSS 9.3 CRITICAL - BaaRai ARTEX before 0.7.1 contains a TOCTOU symlink-following vulnerability in wsWrite, wsMkdir, and wsUpload in server/workspace.go that allows agents to write files outside the workspace. Attackers can plant a symlink… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151915)
- ...and 16 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-8294-qrgq-r2pw** CRITICAL - Convex Auth v1: Password brute force bypassing the sign-in rate limit (npm:@​convex-dev/auth \(fixed 0.0.99\)) - [source](https://github.com/advisories/GHSA-8294-qrgq-r2pw)
- **GHSA-v5f6-vr9p-5pr6** CRITICAL - Convex Auth v1: Account takeover with phone sign-in (npm:@​convex-dev/auth \(fixed 0.0.99\)) - [source](https://github.com/advisories/GHSA-v5f6-vr9p-5pr6)
- **GHSA-27g4-8gfp-mm2j** HIGH - parse-nested-form-data vulnerable to denial of service via large array indices (npm:parse-nested-form-data \(fixed 1.1.0\)) - [source](https://github.com/advisories/GHSA-27g4-8gfp-mm2j)
- **GHSA-2mw9-3rwf-qwcg** HIGH - tedious: Infinite Loop in OutgoingMessageStream via ENVCHANGE PACKET\_SIZE (npm:tedious \(fixed 20.4.1\)) - [source](https://github.com/advisories/GHSA-2mw9-3rwf-qwcg)
- **GHSA-579h-4cfp-fh53** HIGH - convex-dev/auth: Unauthorized cross-table document modification via caller-controlled IDs (npm:@​convex-dev/auth \(fixed 0.0.96\)) - [source](https://github.com/advisories/GHSA-579h-4cfp-fh53)
- **GHSA-x7w9-v9f4-288p** HIGH - Convex CLI hardcoded local deployment secret enables code execution via malicious websites (npm:convex \(fixed 1.41.0\)) - [source](https://github.com/advisories/GHSA-x7w9-v9f4-288p)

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
| CISA Known Exploited Vulnerabilities | OK | 0 | catalog 2026.12.11 |
| NVD \(new CVEs\) | OK | 41 | 801 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 29 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 6 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 890 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
