# Security report 2026-12-24

Generated 2026-12-24 12:31 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (11)

- **CVE-2026-159181** CVSS 8.2 HIGH - python-hdwallet before 3.8.1 contains a cryptographically weak pseudo-random number generator vulnerability in generate\_passphrase\(\) in hdwallet/utils.py that uses random.choice from Python's Mersenne Twister module. At… - **watching: python** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159181)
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

- **CVE-2026-125615** - Six Apart Movable Type - Six Apart Movable Type OS Command Injection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-125615)
- **CVE-2026-144980** - Six Apart Movable Type - Six Apart Movable Type Observable Discrepancy Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144980)
- **CVE-2026-156441** - Quantum CatDV - Quantum CatDV Server Missing Authentication for Critical Function Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156441)
- **CVE-2026-156442** - Quantum CatDV - Quantum CatDV Server Improper Neutralization of Special Elements used in an SQL Command Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156442)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-159181** CVSS 8.2 HIGH - python-hdwallet before 3.8.1 contains a cryptographically weak pseudo-random number generator vulnerability in generate\_passphrase\(\) in hdwallet/utils.py that uses random.choice from Python's Mersenne Twister module. At… - **watching: python** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159181)
- **CVE-2026-158912** CVSS 10.0 CRITICAL - A command injection vulnerability, MTLVULN-1631, has been identified in the NuPoint Unified Messaging \(NPM\) component of Mitel MiCollab which, if successfully exploited, could allow an unauthenticated attacker to conduc… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158912)
- **CVE-2026-158921** CVSS 10.0 CRITICAL - A command injection vulnerability, MTLVULN-1666, has been identified in the Feedback Module of the MiCollab Client Service component of Mitel MiCollab and MiVoice Business Solution Virtual Instance \(MiVB SVI\) which, if… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158921)
- **CVE-2026-158923** CVSS 10.0 CRITICAL - A command injection vulnerability, MTLVULN-1667, has been identified in the MiCollab Client Service component of Mitel MiCollab and MiVoice Business Solution Virtual Instance \(MiVB SVI\) which, if successfully exploited,… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158923)
- **CVE-2026-159152** CVSS 10.0 CRITICAL - facileManager before 6.0.11 contains a missing authentication vulnerability in the client-installer branch of admin-servers.php that allows unauthenticated attackers to retrieve stored ssh\_\* options. Attackers can reque… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159152)
- **CVE-2026-158191** CVSS 9.9 CRITICAL - A tenant with only namespace-scoped edit can create, edit, or delete PeerPod resources custom resources in their own namespace. Peerpods This gives tenants the ability to delete custom PeerPods that name an arbitrary cl… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158191)
- **CVE-2026-159194** CVSS 9.9 CRITICAL - Forgejo before 15.0.15 and 16.x before 17.0.5 allows execution of an attacker-supplied workflow with a pull\_request\_target event \(with access to repository secrets\) because a pull request can be created with an unintend… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159194)
- **CVE-2026-125351** CVSS 9.8 CRITICAL - IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 and IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 could allow a remote unauthenticated attacker to execute arbitrary systems commands d… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-125351)
- **CVE-2026-14284** CVSS 9.8 CRITICAL - A vulnerability in keras-team/keras versions prior to 3.12.3 and 3.15.0 allows for arbitrary code execution when deserializing attacker-controlled configurations using keras.Model.from\_config\(\) or keras.Sequential.from\_… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-14284)
- **CVE-2026-158924** CVSS 9.8 CRITICAL - A command injection vulnerability, MTLVULN-1694, has been identified in the Audio, Web, and Video Conferencing \(AWV\) component of Mitel MiCollab which, if successfully exploited, could allow an unauthenticated attacker… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158924)
- **CVE-2026-17205** CVSS 9.8 CRITICAL - IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to bypass authentication due to improper auth… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-17205)
- **CVE-2026-19235** CVSS 9.8 CRITICAL - Improper neutralization of special elements used in an SQL command \('SQL injection'\) vulnerability in Mysoft Dijital Dönüşüm A.Ş. Kargo CRM allows SQL Injection. This issue affects Kargo CRM: from 03.045 before 04.0268. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-19235)
- **CVE-2026-154786** CVSS 9.6 CRITICAL - Open WebUI is a self-hosted artificial intelligence platform designed to operate entirely offline. Starting in version 0.13.0 and prior to version 0.13.5, the Browser tab's terminal preview proxy normalizes the page pat… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154786)
- **CVE-2026-19180** CVSS 9.4 CRITICAL - Missing authentication for critical function vulnerability in XONA CSG. This issue affects CSG: 5.3.0. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-19180)
- **CVE-2026-154967** CVSS 9.3 CRITICAL - Joomla Extension - yootheme.com - Unauthenticated remote code execution via GraphQL directives in YOOtheme Pro 4.5.0-4.5.36, 5.0.0-5.0.59 - Insufficient validation of directives in GraphQL queries of the page builder al… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154967)
- **CVE-2026-154989** CVSS 9.3 CRITICAL - Joomla Extension - storejextensions.org - Unauthenticated SQL injection in heatmap view in JRealtime Analytics extension 1.0.0-3.16.5 - The search filter of the frontend heatmap view was used in an SQL query without esc… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154989)
- **CVE-2026-155818** CVSS 9.3 CRITICAL - Zbtlink WG3526 firmware 26.08.08 and Zbtlink Z8103AX firmware 26.08.06 contain an unauthenticated OS command injection in the set\_wifi\_client operation of the /cgi-bin/webapi CGI interface. The handler inserts the reque… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155818)
- **CVE-2026-155832** CVSS 9.3 CRITICAL - NocoBase @​nocobase/plugin-block-template from 1.7.0 prior to 2.2.59 contains a privilege escalation vulnerability in the blockTemplates:link action, which any signed-in user may call because the plugin grants every bloc… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155832)
- **CVE-2026-158535** CVSS 9.3 CRITICAL - A weakness has been identified in TOTOLINK N350RT 9.3.5u.6466\_B20250825/9.3.5u.6468\_84ad6c0\_B20250827. Impacted is an unknown function of the file cstecgi.cgi. Executing a manipulation of the argument topicurl can lead… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158535)
- **CVE-2026-158537** CVSS 9.3 CRITICAL - A vulnerability was detected in Tenda FH1201 1.2.0.19\(946\). The impacted element is the function getwebuserpwd of the file /bin/httpd of the component Web Server. The manipulation of the argument mitPASSWORD results in… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158537)
- **CVE-2026-158539** CVSS 9.3 CRITICAL - A vulnerability has been found in D-Link DIR-823X 250416. This impacts an unknown function of the file /usr/sbin/goahead. Such manipulation of the argument sessionid leads to missing authentication. The attack may be la… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158539)
- **CVE-2026-158540** CVSS 9.3 CRITICAL - A vulnerability was found in Tenda AC8 02.03.01.90\_multi. Affected is an unknown function of the file /goform/setWizard. Performing a manipulation of the argument wifiSSID/wifiPwd results in stack-based buffer overflow.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158540)
- **CVE-2026-158779** CVSS 9.3 CRITICAL - Smart Gateways Smart Meter Gateway firmware through 2026120201 contains a default credentials vulnerability that allows unauthenticated remote attackers to gain administrative access through the web interface. Attackers… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158779)
- **CVE-2026-158813** CVSS 9.3 CRITICAL - Milvus 2.6.16 before 2.6.25 and 3.0.0 before 3.0.3 contains a missing authentication vulnerability in HandleAlterConfig\(\) that allows unauthenticated attackers to write arbitrary etcd configuration keys via /management/… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158813)
- **CVE-2026-158879** CVSS 9.3 CRITICAL - InsForge through 2.3.5 contains an authentication bypass vulnerability in findOrCreateThirdPartyUser\(\) that links OAuth identities to existing accounts by unverified provider email. Unauthenticated attackers can registe… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158879)
- ...and 21 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-wm65-64rq-rh8r** HIGH - WsgiDAV: Intermediate-symlink escape bypasses FilesystemProvider containment (pip:wsgidav \(fixed 4.3.5\)) - [source](https://github.com/advisories/GHSA-wm65-64rq-rh8r)

## Node.js releases in window

- **node 27.0.0-alpha.0.5.0** - Node.js 27.0.0-alpha.0.5.0 released - **watching: node.js** - [source](https://nodejs.org/en/blog/vulnerability)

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
| CISA Known Exploited Vulnerabilities | OK | 4 | catalog 2026.12.23 |
| NVD \(new CVEs\) | OK | 46 | 595 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 24 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 1 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 1 | 893 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
