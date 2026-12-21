# Security report 2026-12-21

Generated 2026-12-21 13:01 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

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

- **CVE-2026-115258** CVSS 10.0 CRITICAL - The Chat AI with Dispatcher WordPress plugin before 2.3 does not properly validate a user-supplied file path before deleting the referenced file, allowing unauthenticated users to delete arbitrary files on the server, w… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-115258)
- **CVE-2026-156190** CVSS 10.0 CRITICAL - A vulnerability was determined in Symetrix Edge Audio DSP 1.26. This affects an unknown part of the component arc\_mix\_cgi. Executing a manipulation can lead to os command injection. The attack can be launched remotely.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156190)
- **CVE-2026-156192** CVSS 10.0 CRITICAL - A security flaw has been discovered in Symetrix Edge Audio DSP 1.26. This issue affects the function IsUserAuthenticated of the component arc\_mix\_cgi/arc\_web\_cgi/dialer\_cgi. The manipulation results in improper authenti… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156192)
- **CVE-2026-86036** CVSS 10.0 CRITICAL - WeeChat \(Wee Enhanced Environment for Chat\) is a free chat client. In versions 4.3.0 through 4.9.3, WeeChat's relay password-hash handler has no case for the plain algorithm and returns its initial success result withou… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-86036)
- **CVE-2026-150035** CVSS 9.9 CRITICAL - A security issue was discovered in Cluster API Provider Azure \(CAPZ\) where AzureClusterIdentity.spec.allowedNamespaces was enforced only in the AzureCluster and AzureManagedControlPlane controllers. Other controllers th… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150035)
- **CVE-2026-153060** CVSS 9.9 CRITICAL - A security issue was discovered in Cluster API Provider Azure \(CAPZ\) where the namespace field of AzureClusterIdentity.spec.clientSecret was not validated against the identity's own namespace. On management clusters whe… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153060)
- **CVE-2026-155441** CVSS 9.9 CRITICAL - In MIT krb5 \(aka Kerberos 5\) 1.22.4, an authenticated attacker can cause kadmind to free an invalid pointer during a password-change request. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155441)
- **CVE-2026-108370** CVSS 9.8 CRITICAL - IBM TRIRIGA Application Platform 5.0.0 through 5.0.10 could allow a remote unauthenticated attacker to execute arbitrary code on the system due to the deserialization of untrusted data. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-108370)
- **CVE-2026-115234** CVSS 9.8 CRITICAL - The User Forms WordPress plugin before 1.3 does not properly restrict which account data can be set during its unauthenticated registration process, allowing an attacker to register an account and simultaneously grant i… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-115234)
- **CVE-2026-115238** CVSS 9.8 CRITICAL - The WP Roster WordPress plugin before 2.35 does not perform any authentication, capability, or ownership check in a function that updates WordPress user accounts, allowing unauthenticated attackers to overwrite any user… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-115238)
- **CVE-2026-127465** CVSS 9.8 CRITICAL - Vulnerability in the OpenGrok product of Oracle Open Source Projects. The supported version that is affected is 1.15.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to co… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127465)
- **CVE-2026-128900** CVSS 9.8 CRITICAL - The Photo &amp; Video Reviews for WooCommerce — PVR Media Reviews WordPress plugin before 1.3.8 does not properly validate the type of files uploaded with reviews, allowing unauthenticated users to upload arbitrary files, i… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-128900)
- **CVE-2026-155382** CVSS 9.8 CRITICAL - Tapflow is a self-hosted platform for streaming iOS and Android simulators. In versions up to and including 0.26.1, the relay's serveStatic handler joins an unnormalized request path to the dashboard directory without v… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155382)
- **CVE-2026-155756** CVSS 9.8 CRITICAL - A condition in the R1Soft Server Backup and Continuity Backup Manager agent authentication process involving predictable pseudorandom values may allow an unauthenticated remote party to authenticate as a trusted Backup… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155756)
- **CVE-2026-153059** CVSS 9.6 CRITICAL - A security issue was discovered in Cluster API Provider Azure \(CAPZ\) versions 1.18.0 and later where setting AzureClusterIdentity.spec.certPath causes the CAPZ controller manager to read an arbitrary file from its own p… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153059)
- **CVE-2026-152407** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in 8theme.com XStore xstore allows Blind SQL Injection.This issue affects XStore: from n/a before 9.7.12. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152407)
- **CVE-2026-155980** CVSS 9.3 CRITICAL - A vulnerability was determined in TRENDnet TEW-921DAP 2.13B02/2.18B03. Affected is the function handle\_request of the file /www/json/ezmesh\_connect.lua. This manipulation of the argument dpp\_info causes os command injec… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155980)
- **CVE-2026-155981** CVSS 9.3 CRITICAL - A vulnerability was identified in TRENDnet TEW-921DAP up to 2.13B02. Affected by this vulnerability is the function download\_pic of the file /www/json/get\_func.lua. Such manipulation of the argument url leads to os comm… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155981)
- **CVE-2026-155983** CVSS 9.3 CRITICAL - A weakness has been identified in TRENDnet TEW-921DAP up to 2.18B03. This affects the function cloud\_user\_list\_add of the file /www/json/get\_func.lua of the component JSON Dispatcher. Executing a manipulation of the arg… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155983)
- **CVE-2026-155984** CVSS 9.3 CRITICAL - A security vulnerability has been detected in TRENDnet TEW-921DAP 2.18B03. This vulnerability affects unknown code of the file /www/cgi/ssi. The manipulation leads to missing authentication. The attack can be initiated… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155984)
- **CVE-2026-155989** CVSS 9.3 CRITICAL - A vulnerability was identified in Linksys MR6350 1.1.3.216612/1.1.3.216943. This impacts an unknown function of the file /usr/sbin/sct\_server. The manipulation leads to os command injection. The attack is possible to be… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155989)
- **CVE-2026-155991** CVSS 9.3 CRITICAL - A weakness has been identified in Linksys MR6350 up to 1.1.3.216943. Affected by this vulnerability is the function verify\_linksys\_header of the file /usr/sbin/fwcc of the component Firmware Update. This manipulation ca… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155991)
- **CVE-2026-156015** CVSS 9.3 CRITICAL - Wallos before 5.11.3 contains an information disclosure vulnerability that allows unauthenticated attackers to download the SQLite database stored at db/wallos.db inside the web root on Apache deployments. Attackers can… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156015)
- **CVE-2026-156043** CVSS 9.3 CRITICAL - AVideo before 29.11.0 contains a cross-site scripting vulnerability where socket-callback escaping sanitizers fail to handle arrays and double quotes. Unauthenticated attackers obtain anonymous socket tokens and send fo… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156043)
- **CVE-2026-156044** CVSS 9.3 CRITICAL - AVideo before 29.11.0 contains a cross-site scripting vulnerability where anonymous socket clients relay forged socketLiveONCallback messages whose html reaches jQuery's element constructor. Attackers can obtain an anon… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156044)
- ...and 20 more (see the source).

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
| node | 27 | 27.0.0-alpha.0.4.0 | - | - |
| php | 8.2 | 8.2.37 | 8.2.35 | - |
| php | 8.3 | 8.3.38 | 8.3.36 | - |
| php | 8.4 | 8.4.29 | 8.4.27 | - |
| php | 8.5 | 8.5.14 | 8.5.12 | - |

## Sources

| Source | Status | Items | Note |
|---|---|---|---|
| CISA Known Exploited Vulnerabilities | OK | 0 | catalog 2026.12.18 |
| NVD \(new CVEs\) | OK | 45 | 659 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 34 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 0 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 892 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
