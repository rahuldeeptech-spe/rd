# Security report 2026-12-01

Generated 2026-12-01 23:55 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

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

- **CVE-2026-125160** - TYPO3 TYPO3 CMS - TYPO3 CMS Information Disclosure Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-125160)
- **CVE-2026-61500** - Rejetto HTTP File Server \(HFS\) - Rejetto HTTP File Server \(HFS\) Use of Cryptographically Weak Pseudo-Random Number Generator \(PRNG\) Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-61500)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-137285** CVSS 10.0 CRITICAL - Hard-coded credentials in HPE Networking Central On-Premises \(COP\) could allow an unauthenticated attacker with network access to log in to the appliance over SSH. Successful exploitation could allow an attacker to gain… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-137285)
- **CVE-2026-137286** CVSS 10.0 CRITICAL - A vulnerability exists due to the use of hard-coded credentials in HPE Networking Central On-Premises \(COP\). Successful exploitation could allow an unauthenticated remote attacker to obtain and/or modify sensitive infor… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-137286)
- **CVE-2026-85259** CVSS 10.0 CRITICAL - A Code Injection vulnerability in automated triage workflows in Google Gemini CLI and run-gemini-cli GitHub Action versions prior to 2026-05-12 on GitHub Actions allows an unauthenticated remote attacker to execute arbi… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-85259)
- **CVE-2026-137287** CVSS 9.9 CRITICAL - A privilege escalation vulnerability exists in the API layer of HPE Networking Central On-Premises \(COP\). Successful exploitation could allow a low-privileged authenticated remote attacker to gain administrative access… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-137287)
- **CVE-2026-137288** CVSS 9.9 CRITICAL - Command injection vulnerabilities exist in the affected components of HPE Networking Central On-Premises \(COP\). Successful exploitation could allow a low-privilege authenticated attacker with network access to gain unau… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-137288)
- **CVE-2026-140094** CVSS 9.9 CRITICAL - A flaw was found in openshift-apiserver. Incomplete authorization checks in the TemplateInstance instantiation mechanism allow requests to specify arbitrary group memberships without proper validation. An authenticated… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140094)
- **CVE-2026-124997** CVSS 9.8 CRITICAL - The WP Remote Users Sync plugin for WordPress is vulnerable to Privilege Escalation via Account Takeover in versions up to, and including, 2.3.0. The \`handle\_notification\(\)\` function in the Password sync action resolves… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-124997)
- **CVE-2026-129107** CVSS 9.8 CRITICAL - An unauthenticated remote attacker can obtain hard-coded credentials from exported device data and leverage them to gain administrative access to the affected device. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-129107)
- **CVE-2026-137289** CVSS 9.8 CRITICAL - Insecure deserialization vulnerabilities in an API endpoint of HPE Networking Central On-Premises \(COP\) allow an unauthenticated attacker to circumvent existing authentication controls. Successful exploitation of these… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-137289)
- **CVE-2026-49929** CVSS 9.8 CRITICAL - In hostapd\_process\_ml\_assoc\_req of ieee802\_11\_eht.c, there is a possible out-of-bounds write due to an incorrect bounds check. This could lead to remote escalation of privilege with no additional execution privileges ne… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-49929)
- **CVE-2026-58831** CVSS 9.8 CRITICAL - In multiple locations, there is a possible use-after-free due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not neede… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-58831)
- **CVE-2026-58888** CVSS 9.8 CRITICAL - In wpa\_bss\_update of bss.c, there is a possible use-after-free due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-58888)
- **CVE-2026-58896** CVSS 9.8 CRITICAL - In multiprecision\_fast\_mod\_P256 of p\_256\_multprecision.cc, there is a possible permission bypass due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privilege… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-58896)
- **CVE-2026-58897** CVSS 9.8 CRITICAL - In multiple locations, there is a possible permission bypass due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not ne… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-58897)
- **CVE-2026-58982** CVSS 9.8 CRITICAL - In isEapOnlySafeMethod of EapSessionConfig.java, there is a possible permission bypass due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-58982)
- **CVE-2026-58983** CVSS 9.8 CRITICAL - In isEapOnlySafeMethod of EapSessionConfig.java, there is a possible permission bypass due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-58983)
- **CVE-2026-59024** CVSS 9.8 CRITICAL - In impeg2d\_dec\_i\_mb\_params of impeg2d\_i\_pic.c, there is a possible out-of-bounds write due to a logic error in the code. This could lead to remote code execution with no additional execution privileges needed. User inte… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-59024)
- **CVE-2026-137290** CVSS 9.6 CRITICAL - A server-side request forgery \(SSRF\) vulnerability exists in the API of HPE Networking Central On-Premises \(COP\). Successful exploitation could allow a remote attacker authenticated with low privileges to obtain and/or… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-137290)
- **CVE-2026-113880** CVSS 9.5 CRITICAL - An out-of-bounds write in the illumos NFS server allows a remote attacker to corrupt kernel memory. xdr\_inline\_decode\_nfs\_fh3\(\) in usr/src/uts/common/fs/nfs/nfs3\_xdr.c checks the lengths of the two variable-length field… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-113880)
- **CVE-2026-129715** CVSS 9.5 CRITICAL - Authentication bypass due to implicit type conversion in phpMiniAdmin, versions 1.9.150108 through 1.9.240801, both inclusive. phpMiniAdmin compares the received password with the configured one using a non-strict compa… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-129715)
- **CVE-2026-133347** CVSS 9.4 CRITICAL - Joomla\! Core - \[20261201\] - Core - PHP object injection through file cache guard handling in Joomla 1.5.0-5.4.11, 6.0.0-6.2.1 - The file cache storage removed every occurrence of its protection header from cached data i… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-133347)
- **CVE-2026-16010** CVSS 9.4 CRITICAL - Improper neutralization of input during web page generation \('cross-site scripting'\) vulnerability in ABB Ability™ Edgenius Gateway, ABB Ability™ Edgenius Server, and ABB Ability™ APM Predict. This issue affects Ability… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-16010)
- **CVE-2026-108044** CVSS 9.3 CRITICAL - An unauthenticated remote attacker can use the routing service of the VPN client, which runs with elevated privileges, to modify the Windows routing table. The route validation is ineffective, which allows redirection o… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-108044)
- **CVE-2026-125615** CVSS 9.3 CRITICAL - Movable Type contains an OS command injection vulnerability. Arbitrary OS commands may be executed by sending a specially crafted request to mt-wizard.cgi. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-125615)
- **CVE-2026-128050** CVSS 9.3 CRITICAL - If a new instance of Mirth Connect, Open Integration Engine, or BridgeLink is installed but remains default admin password is not changed and its API port is left exposed on the network, and the Role Based Access Contro… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-128050)
- ...and 26 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-ghv9-86vm-4v8m** CRITICAL - cross-spawn: Command injection on Windows when spawning batch files (npm:cross-spawn \(fixed 7.1.0\), npm:cross-spawn \(fixed 6.0.7\)) - [source](https://github.com/advisories/GHSA-ghv9-86vm-4v8m)
- **GHSA-pf93-24xc-xgxc** CRITICAL - websocket-driver: Message corruption and denial of service triggered by crafted client message (rubygems:websocket-driver \(fixed 0.9.0\)) - [source](https://github.com/advisories/GHSA-pf93-24xc-xgxc)
- **GHSA-v36f-rjg3-3v46** CRITICAL - websocket-driver: Message corruption and denial of service triggered by crafted client message (npm:websocket-driver \(fixed 0.8.0\)) - [source](https://github.com/advisories/GHSA-v36f-rjg3-3v46)
- **GHSA-25mm-r35j-6hgm** HIGH - node-tar UnpackSync never completes sync-stream extraction after any failing entry \(PEND/UNPEND imbalance\) (npm:tar \(fixed 8.0.0\)) - [source](https://github.com/advisories/GHSA-25mm-r35j-6hgm)
- **GHSA-2cv2-jjxv-85fg** HIGH - Malicious code in funcdesc \(PyPI\) (pip:funcdesc, pip:funcdesc) - [source](https://github.com/advisories/GHSA-2cv2-jjxv-85fg)
- **GHSA-2g46-22mc-6gwp** HIGH - node-forge: RSA PKCS#​1 v1.5 signature forgery via extra elements in nested DigestAlgorithm (npm:node-forge \(fixed 1.4.1\)) - [source](https://github.com/advisories/GHSA-2g46-22mc-6gwp)
- **GHSA-2rq8-3rm6-2w8f** HIGH - React Router: Unauthenticated denial of service via unbounded route-manifest path expansion during SSR document rendering (npm:react-router \(fixed 7.18.5\), npm:react-router \(fixed 8.5.1\)) - [source](https://github.com/advisories/GHSA-2rq8-3rm6-2w8f)
- **GHSA-37g9-w4hg-h9qr** HIGH - ws: Memory exhaustion DoS via unbounded automatic pong responses (npm:ws \(fixed 5.2.8\), npm:ws \(fixed 6.2.7\), npm:ws \(fixed 7.5.14\), npm:ws \(fixed 8.23.0\)) - [source](https://github.com/advisories/GHSA-37g9-w4hg-h9qr)
- **GHSA-3g5q-cfh2-cq67** HIGH - NATS Server: Denial of service via repeated pre-authentication leafnode INFO messages (go:github.com/nats-io/nats-server/v2 \(fixed 2.11.17\), go:github.com/nats-io/nats-server/v2 \(fixed 2.12.8\)) - [source](https://github.com/advisories/GHSA-3g5q-cfh2-cq67)
- **GHSA-3qgw-g8j9-rcg4** HIGH - python-semver: Super-quadratic ReDoS in \_LAST\_NUMBER via attacker-controlled version strings (pip:semver \(fixed 3.1.3\)) - [source](https://github.com/advisories/GHSA-3qgw-g8j9-rcg4)
- **GHSA-5qr3-w62x-jmwx** HIGH - Vite+: Code Execution via an Unverified Package Manager Download from a Repository-Named Registry (npm:vite-plus \(fixed 1.5.1\)) - [source](https://github.com/advisories/GHSA-5qr3-w62x-jmwx)
- **GHSA-5w3m-mfwg-9f8r** HIGH - Symfony: X509Authenticator and X509AuthenticationListener Read Escaped RFC 2253 Commas and Bare Slashes Inside a DN Value as RDN Boundaries (composer:symfony/security-http \(fixed 5.4.56\), composer:symfony/security-http \(fixed 6.4.50\), composer:symfony/security-http \(fixed 7.4.23\), composer:symfony/s…) - [source](https://github.com/advisories/GHSA-5w3m-mfwg-9f8r)
- **GHSA-637h-v79h-mvqf** HIGH - OpenFGA: Request timeouts can cause OpenFGA to grant unauthorized access (go:github.com/openfga/openfga \(fixed 1.23.0\)) - [source](https://github.com/advisories/GHSA-637h-v79h-mvqf)
- **GHSA-7487-9gcw-9w8w** HIGH - websocket-driver: Memory exhaustion triggered by buffering of zero-length fragmented frames (npm:websocket-driver \(fixed 0.8.1\)) - [source](https://github.com/advisories/GHSA-7487-9gcw-9w8w)
- **GHSA-8r27-mm5g-38ww** HIGH - blakesmith/ar: Denial of service through negative archive-member size (go:github.com/blakesmith/ar) - [source](https://github.com/advisories/GHSA-8r27-mm5g-38ww)
- **GHSA-8xwq-xv2x-853r** HIGH - codebase-memory-mcp: Heap buffer overflow on artifact import via int-truncated decompression capacity (npm:codebase-memory-mcp \(fixed 0.9.0\), pip:codebase-memory-mcp \(fixed 0.9.0\)) - [source](https://github.com/advisories/GHSA-8xwq-xv2x-853r)
- **GHSA-9g4r-f5gq-qjrr** HIGH - websocket-driver: Denial of service triggered by client sending a single pong frame (npm:websocket-driver \(fixed 0.8.0\)) - [source](https://github.com/advisories/GHSA-9g4r-f5gq-qjrr)
- **GHSA-9wmg-23wv-h297** HIGH - HTML Minifier Next: Regular expressions in \`minify\(\)\` cause O\(n²\) backtracking on ignored and custom-fragment content (npm:html-minifier-next \(fixed 9.1.2\), npm:html-minifier \(fixed 5.0.1\)) - [source](https://github.com/advisories/GHSA-9wmg-23wv-h297)
- **GHSA-c4gv-fww2-jp3r** HIGH - websocket-driver: Denial of service triggered by malformed Sec-WebSocket-Key1 header (npm:websocket-driver \(fixed 0.8.0\)) - [source](https://github.com/advisories/GHSA-c4gv-fww2-jp3r)
- **GHSA-cf2h-pxjq-68xw** HIGH - minimatch: Quadratic compile time for long wildcard patterns \(regression in 11.0.0 \`mergeRows\`\) (npm:minimatch \(fixed 11.0.7\)) - [source](https://github.com/advisories/GHSA-cf2h-pxjq-68xw)
- **GHSA-f858-585q-v7xp** HIGH - FlexViz: Cross-site scripting through a map style in a shared or imported dashboard spec (pip:flexviz \(fixed 0.1.0b5\)) - [source](https://github.com/advisories/GHSA-f858-585q-v7xp)
- **GHSA-gq53-v8w2-gjhj** HIGH - Symfony: ScopingHttpClient Sends the Credentials of Its Default Scope to Other Origins Through Network-Path References (composer:symfony/http-client \(fixed 5.4.56\), composer:symfony/http-client \(fixed 6.4.50\), composer:symfony/http-client \(fixed 7.4.23\), composer:symfony/http-cl…) - [source](https://github.com/advisories/GHSA-gq53-v8w2-gjhj)
- **GHSA-h38r-xrmh-cwhr** HIGH - Symfony: The Serializer Builds UploadedFile Objects From Request Data, Letting a Client Point an Upload at Any Server File (composer:symfony/serializer \(fixed 5.4.56\), composer:symfony/serializer \(fixed 6.4.50\), composer:symfony/serializer \(fixed 7.4.23\), composer:symfony/serializer…) - [source](https://github.com/advisories/GHSA-h38r-xrmh-cwhr)
- **GHSA-hvp5-3mrg-q5hg** HIGH - http-proxy-middleware: Unauthenticated remote gateway crash via an \`Upgrade\` request to a path outside \`pathFilter\` followed by a TCP RST \(ws: true\) (npm:http-proxy-middleware \(fixed 2.0.12\), npm:http-proxy-middleware \(fixed 3.0.11\), npm:http-proxy-middleware \(fixed 4.2.2\)) - [source](https://github.com/advisories/GHSA-hvp5-3mrg-q5hg)
- **GHSA-jwjq-c2gw-w78m** HIGH - Malicious code in executor-engine \(PyPI\) (pip:executor-engine, pip:executor-engine) - [source](https://github.com/advisories/GHSA-jwjq-c2gw-w78m)
- ...and 7 more (see the source).

## Node.js releases in window

- **node 26.14.0** - Node.js 26.14.0 released - **watching: node.js** - [source](https://nodejs.org/en/blog/vulnerability)
- **node 24.23.0** - Node.js 24.23.0 released - **watching: node.js** - [source](https://nodejs.org/en/blog/vulnerability)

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
| CISA Known Exploited Vulnerabilities | OK | 2 | catalog 2026.11.30 |
| NVD \(new CVEs\) | OK | 51 | 647 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 49 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 32 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 2 | 886 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
