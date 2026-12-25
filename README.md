# Security report 2026-12-25

Generated 2026-12-25 12:16 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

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

- **CVE-2026-159443** CVSS 10.0 CRITICAL - facileManager before 6.0.11 contains an sql injection vulnerability that allows unauthenticated attackers to inject SQL through POST parameter names in admin-servers.php client registration. Attackers can use the defaul… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159443)
- **CVE-2026-128955** CVSS 9.8 CRITICAL - Dell System Update, versions prior to 2.3.0.2, contains a Stack-based Buffer Overflow vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to execute arbitrary code. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-128955)
- **CVE-2026-159562** CVSS 9.4 CRITICAL - Argo CD 1.8.0 before 3.4.19, 3.5.0 before 3.5.13, and 3.6.0 before 3.6.7 lets the repo-server, and the commit-server when the Source Hydrator is enabled, follow committed symbolic links into their clone's .git directory… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159562)
- **CVE-2026-159564** CVSS 9.4 CRITICAL - Argo CD from 2.1.0 before 3.4.19, 3.5.13, and 3.6.7 contains an argument injection vulnerability that allows authenticated users with applications,get permission to execute commands in repo-server via a Kustomize helmCh… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159564)
- **CVE-2026-159640** CVSS 9.4 CRITICAL - Dokploy 0.28.0 before 0.31.0 contains an OS command injection and path traversal vulnerability in generateApplyPatchesCommand\(\) that allows authenticated users to inject shell commands via an unsanitized patch filePath.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159640)
- **CVE-2020-37295** CVSS 9.3 CRITICAL - node-git-lib through 1.6.0 contains an OS command injection vulnerability in the add\(\) function in git.js that concatenates the files argument into a git add command. Attackers who control the value passed to add\(\) can… - [source](https://nvd.nist.gov/vuln/detail/CVE-2020-37295)
- **CVE-2026-113346** CVSS 9.3 CRITICAL - Missing Critical Step in Authentication in NEC Platforms,Ltd UNIVERGE SV9100 UC Suite V7.7.3 and earlier allows an unauthenticated third party to gain unauthorized access to information on the server and execute arbitra… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-113346)
- **CVE-2026-143802** CVSS 9.3 CRITICAL - Authorization Bypass Through User-Controlled Key vulnerability in the Vestel Smart Life API, part of the vendor-hosted Vestel Smart Life cloud backend, allows an authenticated attacker to take control of another custome… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-143802)
- **CVE-2026-159417** CVSS 9.3 CRITICAL - Convex Auth before 0.0.99 contains an improper authentication vulnerability in createVerificationCodeImpl\(\) that lets unauthenticated attackers take over accounts by supplying an email parameter to phone providers. Atta… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159417)
- **CVE-2026-159568** CVSS 9.3 CRITICAL - Argo CD from 1.2.0 before 3.4.19, 3.5.x before 3.5.13, and 3.6.x before 3.6.7 contains a stored cross-site scripting vulnerability in the unauthenticated /api/badge endpoint, which inserts Application health status, syn… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159568)
- **CVE-2026-159700** CVSS 9.3 CRITICAL - TastyIgniter core 4.0.0 before 4.6.5 contains a stored cross-site scripting vulnerability in the admin Table widget that renders unescaped cell values as HTML. Authenticated customers can set their name to a script payl… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159700)
- **CVE-2026-155576** CVSS 9.2 CRITICAL - Joomla Extension - joomcoder.com - Unauthenticated remote code execution through file fields in JoomCCK extension 1.0-6.4.8 - The record copy task processed submitted file names of upload fields before the field access… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155576)
- **CVE-2026-159420** CVSS 9.1 CRITICAL - Convex Auth before 0.0.100 contains an improper restriction of excessive authentication attempts in verifyCodeAndSignInImpl\(\) that keys failed-attempt limits on the client-supplied email param. Unauthenticated attackers… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159420)
- **CVE-2026-159421** CVSS 9.1 CRITICAL - Convex Auth 0.0.25 before 0.0.98 contains an improper restriction of excessive authentication attempts in verifyCodeAndSignInImpl\(\) and verifyCodeOnly\(\) that allows unauthenticated attackers to bypass sign-in rate limit… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159421)
- **CVE-2026-159425** CVSS 9.1 CRITICAL - Certimate before 0.4.41 contains an improper certificate validation vulnerability in bizUploadNodeExecutor.Execute\(\) that disables TLS verification when Upload workflow nodes download certificates and private keys from… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159425)
- **CVE-2026-159426** CVSS 9.1 CRITICAL - Certimate through 0.4.42 contains a key exchange without entity authentication vulnerability that allows network attackers to impersonate SSH targets because the internal/tools/ssh client uses ssh.InsecureIgnoreHostKey\(… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159426)
- **CVE-2026-128953** CVSS 9.0 CRITICAL - Dell System Update, versions prior to 2.3.0.2, contains an Improper Limitation of a Pathname to a Restricted Directory \('Path Traversal'\) vulnerability. An unauthenticated attacker with remote access could potentially e… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-128953)
- **CVE-2026-159580** CVSS 9.0 CRITICAL - Argo CD from 2.8.0 before 2.10.0 fails to enforce the --allowed-scm-providers allowlist for Bitbucket Cloud and Azure DevOps pull request generators. Non-admin users who can manage ApplicationSets can point generators a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159580)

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
| node | 27 | 27.0.0-alpha.0.5.0 | - | - |
| php | 8.2 | 8.2.37 | 8.2.35 | - |
| php | 8.3 | 8.3.38 | 8.3.36 | - |
| php | 8.4 | 8.4.29 | 8.4.27 | - |
| php | 8.5 | 8.5.14 | 8.5.12 | - |

## Sources

| Source | Status | Items | Note |
|---|---|---|---|
| CISA Known Exploited Vulnerabilities | OK | 0 | catalog 2026.12.23 |
| NVD \(new CVEs\) | OK | 18 | 325 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 12 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 0 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 893 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
