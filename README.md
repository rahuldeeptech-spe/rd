# Security report 2026-11-29

Generated 2026-11-29 14:17 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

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

- **CVE-2026-138223** CVSS 10.0 CRITICAL - A security vulnerability has been detected in David-Crty Databasement up to 1.7.12. This impacts the function toast of the file app/Traits/Toast.php of the component Toast Notification Helper. The manipulation of the ar… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138223)
- **CVE-2026-138082** CVSS 9.3 CRITICAL - A vulnerability has been found in Tenda AC10U 15.03.06.48\_multi\_TDE01. This vulnerability affects the function ate\_ifconfig\_set of the file /bin/httpd of the component ATE Service. Such manipulation leads to os command… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138082)
- **CVE-2026-138090** CVSS 9.3 CRITICAL - A vulnerability was determined in Tenda AC10U 15.03.06.48. Affected by this issue is the function ate\_ifconfig\_set of the file /bin/httpd of the component ATE Service. Executing a manipulation can lead to os command inj… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138090)
- **CVE-2026-138091** CVSS 9.3 CRITICAL - A vulnerability was identified in Tenda AC10U 15.03.06.48. This affects the function TendaTelnet of the file /goform/telnet of the component Web UI. The manipulation leads to missing authentication. The attack is possib… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138091)
- **CVE-2026-138165** CVSS 9.3 CRITICAL - A flaw has been found in D-Link R15 up to 1.22. Affected is an unknown function of the file /flupl/nodered of the component Upload Handler. Executing a manipulation of the argument filename can lead to os command inject… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138165)
- **CVE-2026-138225** CVSS 9.3 CRITICAL - A flaw has been found in D-Link R95 1.04B04Beta. Affected by this vulnerability is the function SetQoSHostInfo of the file /bin/ssi of the component DHMAPI SOAP Interface. This manipulation of the argument Hostname caus… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138225)
- **CVE-2026-138226** CVSS 9.3 CRITICAL - A vulnerability has been found in D-Link R95 1.04B04Beta. Affected by this issue is the function SetSecureDNSSettings of the file /bin/ssi of the component DHMAPI SOAP interface. Such manipulation of the argument URI le… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138226)
- **CVE-2026-138227** CVSS 9.3 CRITICAL - A vulnerability was found in D-Link R95 1.04B04Beta. This affects the function SetTimeSettings of the file /bin/ssi of the component DHMAPI. Performing a manipulation of the argument TZLocation results in os command inj… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138227)
- **CVE-2026-138274** CVSS 9.3 CRITICAL - A weakness has been identified in Tenda W12 3.0.0.7. The affected element is the function loginCheck of the file /bin/httpd of the component Web Management Interface. This manipulation causes improper authentication. It… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138274)
- **CVE-2026-138378** CVSS 9.1 CRITICAL - react-native-pure-jwt before 3.1.1 on Android contains a signature verification bypass vulnerability that allows unauthenticated attackers to forge tokens because RNPureJwtModule decode\(\) calls JJWT parse\(\) without algo… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138378)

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
| NVD \(new CVEs\) | OK | 10 | 110 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 8 more only mention one \(apps, plugins, libraries\) and are not l… |
| GitHub Advisory Database | OK | 0 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 884 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
