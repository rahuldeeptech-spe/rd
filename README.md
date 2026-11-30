# Security report 2026-11-30

Generated 2026-11-30 16:58 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (10)

- **go 1.26** - REVIEW: upstream go 1.26 is 1.26.11, advisories.tsv is reviewed up to 1.26.10. Read the release notes for new security fixes and update the rules. - **watching: go**
- **go 1.27** - REVIEW: upstream go 1.27 is 1.27.4, advisories.tsv is reviewed up to 1.27.3. Read the release notes for new security fixes and update the rules. - **watching: go**
- **node 22** - REVIEW: upstream node 22 is 22.23.5, advisories.tsv is reviewed up to 22.23.4 and upstream marks it a security release. Read the release notes for new security fixes and update the rules. - **watching: node**
- **node 24** - REVIEW: upstream node 24 is 24.22.3, advisories.tsv is reviewed up to 24.22.1 and upstream marks it a security release. Read the release notes for new security fixes and update the rules. - **watching: node**
- **node 26** - REVIEW: upstream node 26 is 26.13.1, advisories.tsv is reviewed up to 26.12.1 and upstream marks it a security release. Read the release notes for new security fixes and update the rules. - **watching: node**
- **php 8.2** - REVIEW: upstream php 8.2 is 8.2.36, advisories.tsv is reviewed up to 8.2.35. Read the release notes for new security fixes and update the rules. - **watching: php**
- **php 8.3** - REVIEW: upstream php 8.3 is 8.3.37, advisories.tsv is reviewed up to 8.3.36. Read the release notes for new security fixes and update the rules. - **watching: php**
- **php 8.4** - REVIEW: upstream php 8.4 is 8.4.28, advisories.tsv is reviewed up to 8.4.27. Read the release notes for new security fixes and update the rules. - **watching: php**
- **php 8.5** - REVIEW: upstream php 8.5 is 8.5.13, advisories.tsv is reviewed up to 8.5.12. Read the release notes for new security fixes and update the rules. - **watching: php**
- **node 27** - REVIEW: new node branch 27 exists upstream but advisories.tsv has no rule for it \(it falls back to the 'newer' rule\). - **watching: node**

## Actively exploited (CISA KEV, added in window)

No new entries in the window.

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-138286** CVSS 10.0 CRITICAL - A vulnerability was detected in ComputerUseAgent AutoCua up to 0.1.9. The affected element is the function \_is\_owner\_chat of the file AutoCua/mac/remote\_connection/telegram/service.py of the component Telegram Remote-Co… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138286)
- **CVE-2026-137903** CVSS 9.8 CRITICAL - Improper neutralization of special elements used in an SQL command \('SQL injection'\) vulnerability in Yirmibeş Yazılım ve Danışmanlık MY ERP allows SQL Injection. This issue affects MY ERP: before 1.204. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-137903)
- **CVE-2026-138392** CVSS 9.4 CRITICAL - A vulnerability was found in Tenda CP3 Pro 27.5.52.101. This affects the function CNetApp::OnConfigNetwork of the file /bin/Kylin. The manipulation results in command injection. The attack may be launched remotely. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138392)
- **CVE-2026-138445** CVSS 9.4 CRITICAL - Umami through 3.5.0 contains an sql injection vulnerability that allows share token holders or authenticated users to inject SQL by supplying a crafted prefix field in Reports API object filters. Attackers can send craf… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138445)
- **CVE-2026-126628** CVSS 9.3 CRITICAL - Missing Authentication for Critical Function vulnerability in Apache Unomi. This issue affects Apache Unomi: from 2.0.0 before 3.1.0, from 4.0.0-rc1 before 4.0.0. Only deployments with GraphQL enabled are affected; Grap… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-126628)
- **CVE-2026-127148** CVSS 9.3 CRITICAL - The CmpChannelMgr and CmpChannelMgrEmbedded components of the CODESYS Control runtime system performs improper length checking when handling online service packets, resulting in an out-of-bounds write. By sending a spec… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127148)
- **CVE-2026-138287** CVSS 9.3 CRITICAL - A flaw has been found in D-Link DSL-2640B 3.0.6.0.41. The impacted element is the function cgiPortMapQrySwitch of the file portmapcfg.cmd of the component Endpoint. This manipulation of the argument pmapCfgName causes o… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138287)
- **CVE-2026-138288** CVSS 9.3 CRITICAL - A vulnerability has been found in D-Link DSL-2640B 3.0.6.0.41. This affects the function cgiWanCfg of the file /wancfg.cmd. Such manipulation of the argument ifname leads to os command injection. The attack can be launc… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138288)
- **CVE-2026-138290** CVSS 9.3 CRITICAL - A vulnerability was determined in D-Link DSL-2640B 3.0.6.0.41. Affected is the function scoutflt/scinflt of the component IP Filter. Executing a manipulation of the argument srcAddr can lead to os command injection. The… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138290)
- **CVE-2026-138355** CVSS 9.3 CRITICAL - A vulnerability has been found in D-Link R95 1.04B04Beta. This impacts the function SetTriggerPPPoEValidate of the file /bin/ssi of the component DHMAPI SOAP Handler. The manipulation of the argument Username leads to o… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138355)
- **CVE-2026-138361** CVSS 9.3 CRITICAL - A security vulnerability has been detected in D-Link R18 1.20.B01. This issue affects the function is\_session\_valid of the file /bin/httpd of the component DHMAPI. The manipulation of the argument API-AUTH leads to stac… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138361)
- **CVE-2026-138362** CVSS 9.3 CRITICAL - A vulnerability was detected in D-Link R18 A1 1.20.B01. Impacted is the function GetDeviceSettings of the component httpd. The manipulation results in stack-based buffer overflow. The attack may be launched remotely. Th… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138362)
- **CVE-2026-138365** CVSS 9.3 CRITICAL - A vulnerability was found in D-Link R18 A1 1.20.B01. This affects the function is\_session\_valid of the file /bin/httpd. Performing a manipulation results in stack-based buffer overflow. The attack is possible to be carr… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138365)
- **CVE-2026-138366** CVSS 9.3 CRITICAL - A vulnerability was determined in D-Link R18 A1 1.20.B01. This impacts the function GetDeviceSettings\_put of the component httpd. Executing a manipulation of the argument Target can lead to stack-based buffer overflow.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138366)
- **CVE-2026-138391** CVSS 9.3 CRITICAL - A vulnerability has been found in D-Link DI-8100 16.07.26A1. Affected by this issue is the function httpd\_do\_recv of the file /usr/sbin/jhttpd. The manipulation leads to heap-based buffer overflow. The attack may be ini… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138391)
- **CVE-2026-138407** CVSS 9.3 CRITICAL - A vulnerability has been found in Beetel 777VR1 Broadband Router 01.00.09/01.00.09\_55. This issue affects some unknown processing of the component Router Management Console. The manipulation leads to improper authentica… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138407)
- **CVE-2026-138417** CVSS 9.3 CRITICAL - A vulnerability was determined in Tenda AX9 22.03.01.46. This issue affects the function system of the file /goform/setMacFilterCfg of the component Web Management Backend. Executing a manipulation of the argument macFi… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138417)
- **CVE-2026-138424** CVSS 9.3 CRITICAL - A vulnerability has been found in TOTOLINK N350RT 9.3.5u.6466/9.3.5u.6468. Affected by this vulnerability is an unknown functionality of the file cstecgi.cgi of the component Web Management Interface. The manipulation o… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138424)
- **CVE-2026-80278** CVSS 9.3 CRITICAL - The Bluetooth connection is secured by a secret retrieved from Elecq’s cloud platform. Due to missing authorization, this secret could be retrieved for a charging station based on its serial number. The issues were iden… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-80278)
- **CVE-2026-80279** CVSS 9.3 CRITICAL - Due to missing authorization on Elecq’s cloud platform, the PIN code of a charging station could be retrieved based on its serial number. The issues were identified through coordinated testing by ElaadNL. There is no in… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-80279)
- **CVE-2026-80304** CVSS 9.3 CRITICAL - The EYE-SV600 \(EyeM4 logger\) web management interface uses an HMAC-based request authentication mechanism whose signing key is inadequately secured. An attacker with network access to the device can crack the signing ke… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-80304)
- **CVE-2026-119224** CVSS 9.2 CRITICAL - A stack-based buffer overflow in the embedded web server of Reprise Software Reprise License Manager, allows an unauthenticated remote attacker to cause denial of service and potentially execute code via an oversized HT… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-119224)
- **CVE-2026-127071** CVSS 9.2 CRITICAL - The affected products contain a use-after-free vulnerability in the WebSocket handling of the web server component. An unauthenticated remote attacker can send specially crafted WebSocket frames to trigger access to a p… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127071)
- **CVE-2026-81068** CVSS 9.1 CRITICAL - Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Certificate Validation vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, lea… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-81068)

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

No matching advisories in the window.

## Node.js releases in window

No Node.js release in the window.

## Tracked versions (upstream latest vs advisories.tsv)

| Runtime | Branch | Upstream latest | advisories.tsv fixed | Reviewed up to |
|---|---|---|---|---|
| go | 1.26 | 1.26.11 | 1.26.10 | - |
| go | 1.27 | 1.27.4 | 1.27.3 | - |
| node | 22 | 22.23.5 | 22.23.4 | - |
| node | 24 | 24.22.3 | 24.22.1 | - |
| node | 26 | 26.13.1 | 26.12.1 | - |
| node | 27 | 27.0.0-alpha.0.2.0 | - | - |
| php | 8.2 | 8.2.36 | 8.2.35 | - |
| php | 8.3 | 8.3.37 | 8.3.36 | - |
| php | 8.4 | 8.4.28 | 8.4.27 | - |
| php | 8.5 | 8.5.13 | 8.5.12 | - |

## Sources

| Source | Status | Items | Note |
|---|---|---|---|
| CISA Known Exploited Vulnerabilities | OK | 0 | catalog 2026.11.27 |
| NVD \(new CVEs\) | OK | 24 | 1697 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 31 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 0 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 884 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
