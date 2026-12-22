# Security report 2026-12-22

Generated 2026-12-22 12:43 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (11)

- **CVE-2026-156548** CVSS 8.7 HIGH - Nginx UI before 2.9.0 contains a missing authorization vulnerability in the cluster node proxy middleware that allows authenticated users to bypass secure-session step-up by sending an X-Node-ID header. Attackers withou… - **watching: nginx** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156548)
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

- **CVE-2026-156548** CVSS 8.7 HIGH - Nginx UI before 2.9.0 contains a missing authorization vulnerability in the cluster node proxy middleware that allows authenticated users to bypass secure-session step-up by sending an X-Node-ID header. Attackers withou… - **watching: nginx** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156548)
- **CVE-2026-11599** CVSS 9.9 CRITICAL - A flaw was found in the Red Hat OpenShift AI \(RHOAI\) odh-model-controller. This controller processes a URL annotation from InferenceService resources without proper validation. A user with standard edit permissions can… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-11599)
- **CVE-2026-134857** CVSS 9.9 CRITICAL - A flaw was found in trustyai-service-operator. Overly permissive role-based access control \(RBAC\) permissions and missing pod specification validation allow an authenticated user to achieve privilege escalation up to fu… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-134857)
- **CVE-2026-134176** CVSS 9.8 CRITICAL - Improper Neutralization of Special Elements used in an Expression Language Statement \('Expression Language Injection'\) vulnerability in Apache Roller 6.1.6 through 6.1.7. The installer took its page title from the reque… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-134176)
- **CVE-2026-140450** CVSS 9.8 CRITICAL - Improper Limitation of a Pathname to a Restricted Directory Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140450)
- **CVE-2026-140453** CVSS 9.8 CRITICAL - External Control of File Name Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140453)
- **CVE-2026-140454** CVSS 9.8 CRITICAL - Improper Neutralization of Special Elements used in an OS Command Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140454)
- **CVE-2026-140455** CVSS 9.8 CRITICAL - Stack-based Buffer Overflow Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140455)
- **CVE-2026-140456** CVSS 9.8 CRITICAL - Heap-based Buffer Overflow Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140456)
- **CVE-2026-140457** CVSS 9.8 CRITICAL - Missing Authentication for Critical Functionality Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140457)
- **CVE-2026-147724** CVSS 9.8 CRITICAL - The Bricksforge plugin for WordPress is vulnerable to Unauthenticated Arbitrary File Upload leading to Remote Code Execution in all versions up to, and including, 4.1.0. Bricksforge's 3D Model element registers an 'add\_… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-147724)
- **CVE-2026-152738** CVSS 9.8 CRITICAL - Argument injection in Sitejet Builder for cPanel before 4.15.6 allows remote attackers to execute arbitrary commands as the hosting account user. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152738)
- **CVE-2026-155389** CVSS 9.8 CRITICAL - Fireshare facilitates self-hosted media and link sharing. Prior to version 1.7.8, an unauthenticated LDAP Injection in app/server/fireshare/auth.py for the username field, allowing authentication bypass and directory en… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155389)
- **CVE-2026-86704** CVSS 9.8 CRITICAL - The PasswordFree WordPress plugin before 1.1.8 does not correctly verify the login code on one of its REST routes, allowing unauthenticated attackers to obtain a session for any user of the site, including administrator… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-86704)
- **CVE-2026-87751** CVSS 9.8 CRITICAL - The WooCommerce Live Preview WordPress plugin before 3.0.0 does not validate the type or extension of uploaded files before writing them to a publicly accessible directory, allowing unauthenticated users to upload arbit… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-87751)
- **CVE-2026-152231** CVSS 9.6 CRITICAL - Improper neutralization of special elements used in an expression language statement \('expression language injection'\) vulnerability in Apache Syncope. Some annotations placed on Groovy Implementations are processed dir… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-152231)
- **CVE-2026-156532** CVSS 9.5 CRITICAL - OpenPanel before 3.16.2 decodes images fetched from caller-supplied URLs in its unauthenticated /misc/og and /misc/favicon endpoints with sharp \(libvips\), which selects its decoder by magic bytes despite a Content-Type… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156532)
- **CVE-2026-140452** CVSS 9.4 CRITICAL - External Control of File Name Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140452)
- **CVE-2026-156530** CVSS 9.4 CRITICAL - OpenPanel before 3.38.0 contains a sandbox escape vulnerability in the webhook JavaScript template validator that allows project members with write access to execute host-realm code. Attackers can shadow globalThis and… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156530)
- **CVE-2017-20293** CVSS 9.3 CRITICAL - localeval before 15.3.0 contains a sandbox escape vulnerability in localeval\(\) and the child.js message handler that allows attackers supplying evaluated code to break out of vm.runInNewContext\(\). Attackers can reach th… - [source](https://nvd.nist.gov/vuln/detail/CVE-2017-20293)
- **CVE-2019-25787** CVSS 9.3 CRITICAL - require-node 1.1.5 before 1.3.4 and 2.0.0 before 2.0.4 contains a path traversal vulnerability in getModuleInstance\(\) in index.js that allows unauthenticated attackers to load arbitrary modules. Attackers can send ../ s… - [source](https://nvd.nist.gov/vuln/detail/CVE-2019-25787)
- **CVE-2019-25788** CVSS 9.3 CRITICAL - wiki-plugin-datalog 0.1.0 before 0.1.6 contains an unauthenticated OS command injection vulnerability in the GET /plugin/datalog/curl route in server/server.js. Attackers can send a url parameter containing a single quo… - [source](https://nvd.nist.gov/vuln/detail/CVE-2019-25788)
- **CVE-2019-25789** CVSS 9.3 CRITICAL - node-wifi before 2.0.12 contains an OS command injection vulnerability that allows attackers to execute operating system commands by supplying crafted ssid or password values to connect\(\) or deleteConnection\(\). Attacker… - [source](https://nvd.nist.gov/vuln/detail/CVE-2019-25789)
- **CVE-2020-37292** CVSS 9.3 CRITICAL - git-tags-remote before 1.0.4 contains an OS command injection vulnerability in the lsRemoteTags\(\) helper that allows attackers to execute commands by supplying a crafted repository argument to get\(\) or latest\(\). Attacke… - [source](https://nvd.nist.gov/vuln/detail/CVE-2020-37292)
- **CVE-2020-37293** CVSS 9.3 CRITICAL - Keymetrics vizion before 2.1.0 contains an OS command injection vulnerability in git.revert\(\) that concatenates the revertTo\(\) revision value into a git reset command. Attackers controlling the revision argument can inj… - [source](https://nvd.nist.gov/vuln/detail/CVE-2020-37293)
- ...and 43 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-7cfq-22r6-qp73** HIGH - Docker Engine insecure-registry fallback via malicious DNS responses (go:github.com/moby/moby/v2 \(fixed 2.0.0-beta.25\), go:github.com/docker/docker) - [source](https://github.com/advisories/GHSA-7cfq-22r6-qp73)
- **GHSA-f763-mv98-7rv9** HIGH - mysql2: SQL injection under the server's NO\_BACKSLASH\_ESCAPES SQL mode (npm:mysql2 \(fixed 3.25.0\)) - [source](https://github.com/advisories/GHSA-f763-mv98-7rv9)
- **GHSA-gvwc-5hr5-44p8** HIGH - probe-image-size EXIF sub-IFD fan-out blocks the event loop \(9.6 KB JPEG, 23 s\) (npm:probe-image-size \(fixed 7.5.0\)) - [source](https://github.com/advisories/GHSA-gvwc-5hr5-44p8)
- **GHSA-jqc8-qjfv-5m6r** HIGH - numcodecs: Arbitrary code execution when decoding data with the Pickle codec (pip:numcodecs \(fixed 0.17.1\), pip:numcodecs \(fixed 0.16.6\), pip:numcodecs \(fixed 0.15.2\)) - [source](https://github.com/advisories/GHSA-jqc8-qjfv-5m6r)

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
| NVD \(new CVEs\) | OK | 68 | 724 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 32 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 4 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 892 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
