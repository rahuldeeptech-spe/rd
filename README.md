# Security report 2026-12-17

Generated 2026-12-17 11:42 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (15)

- **CVE-2024-38474** - Apache HTTP Server - Apache HTTP Server Improper Encoding or Escaping of Output Vulnerability - **watching: apache-httpd** - [source](https://nvd.nist.gov/vuln/detail/CVE-2024-38474)
- **CVE-2026-152995** CVSS 7.3 HIGH - Docker Desktop Enhanced Container Isolation \(ECI\) left sensitive VM device nodes world-readable and writable. An attacker in an ECI container given a VM block device, through privileged mode or an explicit device mappin… - **watching: docker** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152995)
- **CVE-2026-154488** UNSCORED - In containerd 2.2 before 2.2.10 and 2.3 before 2.3.7 on Linux, the CRI plugin leaks read-only mounts and pinned snapshots when restoring a container from a checkpoint image fails. Repeatedly creating containers from a c… - **watching: docker** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154488)
- **CVE-2026-154489** UNSCORED - In containerd 2.0 before 2.0.14, 2.2 before 2.2.10, 2.3 before 2.3.7 and 2.4 before 2.4.2, an image pull writes layer data into the content store without limiting the incoming bytes to the layer's declared size before i… - **watching: docker** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154489)
- **CVE-2026-154490** UNSCORED - In containerd 2.2 before 2.2.10, 2.3 before 2.3.7 and 2.4 before 2.4.2, a registry can crash the containerd daemon during an image pull when parallel layer fetch is enabled. A crafted Content-Length header in the regist… - **watching: docker** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154490)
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

- **CVE-2024-38474** - Apache HTTP Server - Apache HTTP Server Improper Encoding or Escaping of Output Vulnerability - **watching: apache-httpd** - [source](https://nvd.nist.gov/vuln/detail/CVE-2024-38474)
- **CVE-2022-0342** - Zyxel Multiple Firewalls - Zyxel Multiple Firewalls Improper Authentication Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2022-0342)
- **CVE-2022-26771** - Apple Multiple Products - Apple Multiple Products Out-of-Bounds Write Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2022-26771)
- **CVE-2022-32793** - Apple Multiple Products - Apple Multiple Products Out-of-Bounds Write Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2022-32793)
- **CVE-2023-45648** - Apache Tomcat - Apache Tomcat Improper Input Validation Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2023-45648)
- **CVE-2024-25608** - Liferay Portal and DXP - Liferay Portal and DXP Open Redirect Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2024-25608)
- **CVE-2024-3157** - Google Chromium - Google Chromium Out-of-Bounds Write Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2024-3157)
- **CVE-2024-37152** - Argo Project Argo CD - Argo Project Argo CD Improper Authentication Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2024-37152)
- **CVE-2025-29927** - Vercel Next.js - Vercel Next.js Improper Authorization Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2025-29927)
- **CVE-2025-4123** - Grafana Grafana - Grafana Cross-Site Scripting and Open Redirect Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2025-4123)
- **CVE-2025-4388** - Liferay Portal and DXP - Liferay Portal and DXP Cross-Site Scripting Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2025-4388)
- **CVE-2025-4576** - Liferay Portal and DXP - Liferay Portal and DXP Cross-Site Scripting Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2025-4576)
- **CVE-2025-46337** - ADOdb ADOdb - ADOdb SQL Injection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2025-46337)
- **CVE-2025-54249** - Adobe Experience Manager - Adobe Experience Manager Server-Side Request Forgery Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2025-54249)
- **CVE-2026-120017** - SAP NetWeaver AS ABAP and ABAP Platform - SAP NetWeaver AS ABAP and ABAP Platform Improper Verification of Cryptographic Signature Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-120017)
- **CVE-2026-131524** - Cisco Secure Firewall Adaptive Security Appliance \(ASA\) Software and Secure Firewall Threat Defense \(FTD\) Software - Cisco Secure Firewall Adaptive Security Appliance \(ASA\) Software and Secure Firewall Threat Defense \(F… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-131524)
- **CVE-2026-142383** - Fortinet FortiWeb - Fortinet FortiWeb Path Traversal Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-142383)
- **CVE-2026-145705** - Microsoft Windows - Microsoft Windows Out-of-bounds Read Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145705)
- **CVE-2026-41225** - F5 BIG-IP - F5 BIG-IP Incorrect Use of Privileged APIs Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-41225)
- **CVE-2026-58072** - Veeam Service Provider Console - Veeam Service Provider Console Path Traversal Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-58072)
- **CVE-2026-58073** - Veeam Service Provider Console - Veeam Service Provider Console Authentication Bypass Using an Alternate Path or Channel Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-58073)
- **CVE-2026-86934** - Claris FileMaker Server - Claris FileMaker Server Authorization Bypass Through User-Controlled Key Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-86934)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-152995** CVSS 7.3 HIGH - Docker Desktop Enhanced Container Isolation \(ECI\) left sensitive VM device nodes world-readable and writable. An attacker in an ECI container given a VM block device, through privileged mode or an explicit device mappin… - **watching: docker** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152995)
- **CVE-2026-154488** UNSCORED - In containerd 2.2 before 2.2.10 and 2.3 before 2.3.7 on Linux, the CRI plugin leaks read-only mounts and pinned snapshots when restoring a container from a checkpoint image fails. Repeatedly creating containers from a c… - **watching: docker** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154488)
- **CVE-2026-154489** UNSCORED - In containerd 2.0 before 2.0.14, 2.2 before 2.2.10, 2.3 before 2.3.7 and 2.4 before 2.4.2, an image pull writes layer data into the content store without limiting the incoming bytes to the layer's declared size before i… - **watching: docker** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154489)
- **CVE-2026-154490** UNSCORED - In containerd 2.2 before 2.2.10, 2.3 before 2.3.7 and 2.4 before 2.4.2, a registry can crash the containerd daemon during an image pull when parallel layer fetch is enabled. A crafted Content-Length header in the regist… - **watching: docker** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154490)
- **CVE-2026-131524** CVSS 10.0 CRITICAL - A vulnerability in the VPN web server of Cisco Secure Firewall Adaptive Security Appliance \(ASA\) Software and Cisco Secure Firewall Threat Defense \(FTD\) Software could allow an unauthenticated, remote attacker to execut… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-131524)
- **CVE-2026-145683** CVSS 9.9 CRITICAL - In transaction and statement pooling mode, PgBouncer before 1.26.2 can release a server connection back to the pool while its client is still forwarding a packet to it. The rest of that packet is then sent to whichever… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145683)
- **CVE-2026-154632** CVSS 9.9 CRITICAL - Source review identified potential credential disclosure in 3scale Operator. Tenant-controlled resource references can make the operator read credentials from another namespace and send them to a tenant-selected endpoin… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154632)
- **CVE-2026-145679** CVSS 9.8 CRITICAL - In PgBouncer 1.25.0 through 1.26.1, with auth\_type = hba and an HBA file containing ldap rules for non-replication connections, the wrong HBA rule is checked for replication connections. An unauthenticated remote attack… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145679)
- **CVE-2026-145680** CVSS 9.8 CRITICAL - PgBouncer before 1.26.2 accepts a SCRAM login with an empty password for users whose stored password is empty. This includes users listed in auth\_file without a password, users removed from auth\_file followed by a reloa… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145680)
- **CVE-2026-149931** CVSS 9.4 CRITICAL - Incomplete list of disallowed inputs in the workflow script sandbox in Kiro Crew before 0.8.0 might allow a remote unauthenticated actor to run arbitrary commands as the account running the Kiro Crew gateway, outside th… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149931)
- **CVE-2026-121878** CVSS 9.3 CRITICAL - A vulnerability has been identified in SICAM FSI Manager \(All versions &lt; V1.5.0\). Hard-Coded Credentials Authentication Bypass which could allow an unauthenticated remote attacker to execute arbitrary code - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-121878)
- **CVE-2026-122002** CVSS 9.3 CRITICAL - Missing authorization in the global control plane of Kong Mesh allows a client that can open a KDS connection to install an API token signing key and issue administrator tokens for that control plane. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-122002)
- **CVE-2026-124849** CVSS 9.3 CRITICAL - Trusted Firmware-M \(TF-M\) contains an incorrect Image Signal Processor \(ISP\) security configuration in the Arm Corstone-320 platform implementation. TF-M grants Non-secure software access to the Mali-C55 ISP control reg… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-124849)
- **CVE-2026-146801** CVSS 9.3 CRITICAL - Joomla Extension - tzportfolio.com - Unauthenticated SQL injection in portfolio and search views in TZ Portfolio extension 4.0.0-4.1.2 - The shownIds, igCatId and igTagId request values and the keys of the fields reques… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146801)
- **CVE-2026-146805** CVSS 9.3 CRITICAL - Joomla Extension - tzportfolio.com - Unauthenticated SQL injection in portfolio view in TZ Portfolio+ extension 2.2.5-2.7.3 - The shownIds request value was used in an SQL query of the portfolio view without integer cas… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146805)
- **CVE-2026-151314** CVSS 9.3 CRITICAL - Improper Access Control vulnerability in Wikimedia Foundation MediaWiki - ExternalData Extension. This vulnerability is associated with program files i18n/en.json, i18n/qqq.json, includes/parsers/EDParserArchive.php. Th… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-151314)
- **CVE-2026-152186** CVSS 9.3 CRITICAL - Use of Hard-coded Cryptographic Key vulnerability in oban-bg oban\_web \(the standalone ghcr.io/oban-bg/oban-dash image\) allows an unauthenticated attacker to take full control of the dashboard via a forged LiveView sessi… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152186)
- **CVE-2026-153354** CVSS 9.3 CRITICAL - Improper Control of Generation of Code \('Code Injection'\) vulnerability in Wikimedia Foundation MediaWiki - ExternalData Extension. This vulnerability is associated with program files includes/EDParsesParams.php. This i… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153354)
- **CVE-2026-153405** CVSS 9.3 CRITICAL - A vulnerability was determined in Tenda AC18 15.03.05.19. Affected is the function tpi\_set\_user\_policy of the component netctrl. Executing a manipulation can lead to os command injection. The attack can be launched remo… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153405)
- **CVE-2026-153406** CVSS 9.3 CRITICAL - A vulnerability was identified in TOTOLINK EX200 5.2.3c.7200\_B20190524. Affected by this vulnerability is the function setPasswordCfg of the file /tmp/loginAuth of the component Page Authentication. The manipulation of… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-153406)
- **CVE-2026-154160** CVSS 9.3 CRITICAL - A vulnerability was identified in D-Link DIR-615 5.11RU. This vulnerability affects the function FUN\_0042cf54 of the file /sbin/httpd of the component HTTP Request Handler. The manipulation of the argument SOAPAction le… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154160)
- **CVE-2026-154162** CVSS 9.3 CRITICAL - aprsc 2.0.20 before 3.0.2 contains a heap-based out-of-bounds write in filter\_parse\_one\_callsignset\(\) that allows unauthenticated attackers to corrupt memory via extended callsign-set filters. Attackers can send one log… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-154162)
- **CVE-2026-73689** CVSS 9.3 CRITICAL - ICTBroadcast before 7.3.01 contains an unauthenticated SQL injection vulnerability in the response.php delivery and inbound webhook that allows remote attackers to read and modify the application database. The webhook r… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-73689)
- **CVE-2026-86568** CVSS 9.3 CRITICAL - A vulnerability in Microchip eCos, Microchip VSC6810 CEServices, Microchip VSC6812 WebStaX, Microchip VSC6813 SMBStaX, and Microchip VSC6815 IStaX allows Query System for Information. This issue affects eCos: through 3.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-86568)
- **CVE-2026-140986** CVSS 9.2 CRITICAL - In Eclipse Grizzly versions before 5.0.4, the HTTP/2 implementation does not decode the rest of a request header block after rejecting one of its fields with a stream error \(for example, a header value containing a hori… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140986)
- ...and 12 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-p4f5-76q4-ffq7** CRITICAL - Vite: Network-exposed development server permits remote code execution (npm:vite \(fixed 8.3.7\), npm:vite \(fixed 8.2.5\), npm:vite \(fixed 8.1.7\), npm:vite \(fixed 7.3.8\)) - [source](https://github.com/advisories/GHSA-p4f5-76q4-ffq7)
- **GHSA-qc22-rmgc-vg94** CRITICAL - MONAILabel: Path traversal in datastore upload endpoints allows arbitrary file write (pip:monailabel \(fixed 0.8.6\)) - [source](https://github.com/advisories/GHSA-qc22-rmgc-vg94)
- **GHSA-v267-gpq6-pvhv** HIGH - vllm: Oversized images can exhaust server memory and disrupt service (pip:vllm \(fixed 0.25.0\)) - [source](https://github.com/advisories/GHSA-v267-gpq6-pvhv)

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
| CISA Known Exploited Vulnerabilities | OK | 22 | catalog 2026.12.16 |
| NVD \(new CVEs\) | OK | 37 | 780 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 4 more only mention one \(apps, plugins, libraries\) and are not l… |
| GitHub Advisory Database | OK | 3 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 890 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
