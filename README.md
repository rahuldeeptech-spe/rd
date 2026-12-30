# Security report 2026-12-30

Generated 2026-12-30 12:53 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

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

- **CVE-2020-15175** - GLPI Project / Teclib GLPI - Teclib GLPI Files or Directories Accessible to External Parties Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2020-15175)
- **CVE-2026-149358** - CAREL boss Supervisors - CAREL boss Supervisors Use of Weak Credentials Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149358)
- **CVE-2026-161211** - Validator Nu.Validator - Validator Nu.Validator Improper Control of Generation of Code Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161211)
- **CVE-2026-52728** - pluginsGLPI GenericObject - pluginsGLPI GenericObject Improper Control of Generation of Code Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-52728)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-161581** CVSS 10.0 CRITICAL - A vulnerability was identified in Mercury B360G 1.0.5 Build 20241220 Rel.16619. Impacted is the function uhttpdSetPassword of the component Dms Web Management Daemon. The manipulation of the argument Password leads to i… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161581)
- **CVE-2026-159389** CVSS 9.9 CRITICAL - Improper Control of Generation of Code \('Code Injection'\) vulnerability in ShortPixel ShortPixel Image Optimizer shortpixel-image-optimiser allows Remote Code Inclusion.This issue affects ShortPixel Image Optimizer: fro… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159389)
- **CVE-2026-157155** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in KaizenCoders Update URLs &amp; Quick and Easy way to search old links and replace them with new links in WordPress update-urls allows Object Injection.This issue affects Up… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-157155)
- **CVE-2026-158502** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in Pepro Dev. Group PeproDev Ultimate Invoice pepro-ultimate-invoice allows Object Injection.This issue affects PeproDev Ultimate Invoice: from n/a through 3.2.56. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158502)
- **CVE-2026-158972** CVSS 9.8 CRITICAL - Incorrect Privilege Assignment vulnerability in WordLift Srl WordLift wordlift allows Privilege Escalation.This issue affects WordLift: from n/a through 3.54.20. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158972)
- **CVE-2026-159722** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in Viszt Péter Csomagpontok és szállítási címkék WooCommerce-hez hungarian-pickup-points-for-woocommerce allows Object Injection.This issue affects Csomagpontok és szállít… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159722)
- **CVE-2026-160458** CVSS 9.8 CRITICAL - oc-id, the account-management web service in Cinc Server 14.14.1 through 15.x before 15.10.136, signs the password-reset links it emails with a fixed default key that ships in its public source code, instead of the secr… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160458)
- **CVE-2026-162399** CVSS 9.8 CRITICAL - A flaw was found in the redis resource agent in resource-agents, which is used to manage Redis or Valkey servers in Pacemaker clusters. The agent processes the managed server's INFO response in an unsafe way, allowing a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-162399)
- **CVE-2026-162355** CVSS 9.6 CRITICAL - A malicious actor with access to the network and low privileges could exploit an External Control of File Name or Path vulnerability found in UniFi OS to obtain sensitive information that could be used to make unauthori… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-162355)
- **CVE-2026-162356** CVSS 9.6 CRITICAL - A malicious actor with access to the network and low privileges could exploit a Missing Authorization vulnerability found in UniFi OS to obtain sensitive information that could be used to make unauthorized changes to us… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-162356)
- **CVE-2023-54432** CVSS 9.3 CRITICAL - PGYER CodeFever before commit 21078db contains an authentication bypass vulnerability that allows unauthenticated attackers to reset account passwords by predicting TOTP-based reset codes derived from a default salt. At… - [source](https://nvd.nist.gov/vuln/detail/CVE-2023-54432)
- **CVE-2026-126502** CVSS 9.3 CRITICAL - The Omada Controller contains an arbitrary code execution vulnerability in its internal cluster-coordination service due to insufficient validation of class and method names during reflective method invocation. Successf… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-126502)
- **CVE-2026-155580** CVSS 9.3 CRITICAL - Joomla Extension - fabrikar.com - Unauthenticated SQL injection in list filters in Fabrik 1.0.0-4.7.10, 5.0.0-5.6.0 - Submitted list filter values were used in SQL queries without sufficient escaping, allowing unauthent… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155580)
- **CVE-2026-155583** CVSS 9.3 CRITICAL - Joomla Extension - fabrikar.com - Unauthenticated SQL injection in list filter conditions in and not in in Fabrik 1.0.0-4.7.10, 5.0.0-5.6.0 - Values of list filters with the conditions "in" and "not in" were not escaped… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155583)
- **CVE-2026-157129** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in Jegstudio Gutenverse gutenverse allows Blind SQL Injection.This issue affects Gutenverse: from n/a through 4.2.6. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-157129)
- **CVE-2026-159305** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in Ultimate Member JobBoardWP – Job Board Listings and Submissions jobboardwp allows Blind SQL Injection.This issue affe… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159305)
- **CVE-2026-159673** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in Cryout Creations Tempera tempera allows Blind SQL Injection.This issue affects Tempera: from n/a through 1.8.4. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159673)
- **CVE-2026-159675** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in Cyberchimps Responsive responsive allows Blind SQL Injection.This issue affects Responsive: from n/a through 6.5.5. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159675)
- **CVE-2026-159678** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in Podlove org Podlove Podcast Publisher podlove-podcasting-plugin-for-wordpress allows SQL Injection.This issue affects… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159678)
- **CVE-2026-159725** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in Groundhogg Groundhogg groundhogg allows SQL Injection.This issue affects Groundhogg: from n/a through 4.14.3. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159725)
- **CVE-2026-159735** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in Designinvento DirectoryPress directorypress allows Blind SQL Injection.This issue affects DirectoryPress: from n/a th… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159735)
- **CVE-2026-159748** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in plainware Locatoraid Store Locator locatoraid allows SQL Injection.This issue affects Locatoraid Store Locator: from… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159748)
- **CVE-2026-159752** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in Cryout Creations Parabola parabola allows Blind SQL Injection.This issue affects Parabola: from n/a through 2.4.3. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-159752)
- **CVE-2026-160368** CVSS 9.3 CRITICAL - Joomla Extension - joomboost.com - SQL injection in list sorting in JoomVideos extension 1.0.0-6.1.7 - The sort column of lists on the site and in the administrator was used in database queries without being limited to… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-160368)
- **CVE-2026-161531** CVSS 9.3 CRITICAL - A vulnerability was determined in TRENDnet TEW-673GRU 1.00B40. The affected element is an unknown function of the component httpd HNAP handler. This manipulation causes missing authorization. Remote exploitation of the… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-161531)
- ...and 43 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-764j-84wf-2r33** CRITICAL - brotlic-sys has out-of-bounds write in bundled brotli C decoder (rust:brotlic-sys \(fixed 0.2.3\)) - [source](https://github.com/advisories/GHSA-764j-84wf-2r33)
- **GHSA-x524-jrqf-vwq6** CRITICAL - Brotli4j has out-of-bounds write in bundled Brotli decoder \(CVE-2026-111497\) (maven:com.aayushatharva.brotli4j:brotli4j \(fixed 1.24.0\), maven:com.aayushatharva.brotli4j:all \(fixed 1.24.0\), maven:com.aayushatharva.brotli4j:native-linux-x8…) - [source](https://github.com/advisories/GHSA-x524-jrqf-vwq6)
- **GHSA-2292-gf72-4xc6** HIGH - Cube: SQL Injection in the Athena driver via a specially crafted request (npm:@​cubejs-backend/athena-driver \(fixed 1.4.4\), npm:@​cubejs-backend/athena-driver \(fixed 1.6.70\), npm:@​cubejs-backend/athena-driver \(fixed 1.7.12\)) - [source](https://github.com/advisories/GHSA-2292-gf72-4xc6)
- **GHSA-3749-gxg9-4qm7** HIGH - Forge: X.509 name constraints bypass via the deprecated subjectAltName extension OID (npm:node-forge \(fixed 1.4.5\)) - [source](https://github.com/advisories/GHSA-3749-gxg9-4qm7)
- **GHSA-4f2g-8g52-xpr2** HIGH - Forge: basicConstraints bypass via duplicate extensions in verifyCertificateChain\(\) (npm:node-forge \(fixed 1.4.5\)) - [source](https://github.com/advisories/GHSA-4f2g-8g52-xpr2)
- **GHSA-54mv-5qqw-jjmg** HIGH - Forge: Denial of service via long host names in X.509 name constraint checks (npm:node-forge \(fixed 1.4.6\)) - [source](https://github.com/advisories/GHSA-54mv-5qqw-jjmg)
- **GHSA-663w-cv8g-jj2p** HIGH - Bun's bundled brotli decoder has an out-of-bounds write \(CVE-2026-111497\) (npm:bun \(fixed 1.4.4\)) - [source](https://github.com/advisories/GHSA-663w-cv8g-jj2p)
- **GHSA-6946-mq52-g438** HIGH - Uproot: Code Injection via TStreamerInfo Metadata (pip:uproot \(fixed 5.7.5\)) - [source](https://github.com/advisories/GHSA-6946-mq52-g438)
- **GHSA-6jp5-wpxx-g65c** HIGH - Forge: Denial of service via many signature checks in certificate chain verification (npm:node-forge \(fixed 1.5.0\)) - [source](https://github.com/advisories/GHSA-6jp5-wpxx-g65c)
- **GHSA-6pgf-8pq2-6hv6** HIGH - Forge: Denial of service via unbounded PBE iteration counts in PKCS#​12 and encrypted private keys (npm:node-forge \(fixed 1.4.5\)) - [source](https://github.com/advisories/GHSA-6pgf-8pq2-6hv6)
- **GHSA-7v6x-962f-pq9p** HIGH - Forge: TLS certificate verification bypass when replies are processed synchronously (npm:node-forge \(fixed 1.4.6\)) - [source](https://github.com/advisories/GHSA-7v6x-962f-pq9p)
- **GHSA-8hjf-fpv2-qp3w** HIGH - HTML Minifier: Denial of service through quadratic processing time on crafted input (npm:html-minifier \(fixed 5.6.1\), npm:html-minifier-next, npm:html-minifier-terser) - [source](https://github.com/advisories/GHSA-8hjf-fpv2-qp3w)
- **GHSA-9hp4-wvx6-pwcw** HIGH - Vite+: Code execution via unverified user-selected package manager download from a repository-named registry (npm:vite-plus \(fixed 1.11.1\)) - [source](https://github.com/advisories/GHSA-9hp4-wvx6-pwcw)
- **GHSA-ff83-cvp9-h5h3** HIGH - Vite+: Repository .npmrc can plant a shared pnpm binary that the global shim and other projects later execute (npm:vite-plus \(fixed 1.11.1\)) - [source](https://github.com/advisories/GHSA-ff83-cvp9-h5h3)
- **GHSA-fmgx-xj44-xhxr** HIGH - Forge: RSA public-key operations accept keys of any size (npm:node-forge \(fixed 1.4.5\)) - [source](https://github.com/advisories/GHSA-fmgx-xj44-xhxr)
- **GHSA-fqqw-8w82-9whr** HIGH - HTML Minifier: Template injection through escaped template delimiters that minification decodes (npm:html-minifier \(fixed 5.6.4\), npm:html-minifier-next, npm:html-minifier-terser) - [source](https://github.com/advisories/GHSA-fqqw-8w82-9whr)
- **GHSA-fqv4-87wh-p5jg** HIGH - blink-server: Agent-authenticated OTLP requests reach the Node.js Brotli decoder \(CVE-2026-111497\) (npm:blink-server \(fixed 0.1.6\)) - [source](https://github.com/advisories/GHSA-fqv4-87wh-p5jg)
- **GHSA-g43v-85q5-vxpx** HIGH - Forge: Name constraints bypass via a trailing dot in host names in verifyCertificateChain\(\) (npm:node-forge \(fixed 1.4.5\)) - [source](https://github.com/advisories/GHSA-g43v-85q5-vxpx)
- **GHSA-g8j9-wcpg-fwqf** HIGH - ReactNative Run: Untrusted npm lifecycle scripts executed server-side and service bound to all interfaces in reactnative-esm (npm:rnrun \(fixed 0.4.0\)) - [source](https://github.com/advisories/GHSA-g8j9-wcpg-fwqf)
- **GHSA-gcvg-jpfh-4xm8** HIGH - code-server has unauthenticated remote code execution through the bundled Node.js Brotli decoder \(CVE-2026-111497\) (npm:code-server \(fixed 4.141.1\)) - [source](https://github.com/advisories/GHSA-gcvg-jpfh-4xm8)
- **GHSA-h9gv-f842-2hfx** HIGH - Vite+: Repository-controlled vite-plus package executes during shell completion (npm:vite-plus \(fixed 1.11.1\)) - [source](https://github.com/advisories/GHSA-h9gv-f842-2hfx)
- **GHSA-hfjj-rfm5-6x53** HIGH - Cube: SQL Injection in database drivers via a specially crafted request (npm:@​cubejs-backend/prestodb-driver \(fixed 1.4.4\), npm:@​cubejs-backend/prestodb-driver \(fixed 1.6.70\), npm:@​cubejs-backend/prestodb-driver \(fixed 1.7.12\), npm:…) - [source](https://github.com/advisories/GHSA-hfjj-rfm5-6x53)
- **GHSA-hvfg-x766-5wj9** HIGH - Forge: ASN.1 quadratic parsing time via BIT STRING decoding (npm:node-forge \(fixed 1.4.5\)) - [source](https://github.com/advisories/GHSA-hvfg-x766-5wj9)
- **GHSA-jc59-wq3q-r794** HIGH - @​coder/xum and mux have nauthenticated request bodies and server responses reach the Node.js Brotli decoder \(CVE-2026-111497\) (npm:@​coder/xum \(fixed 0.31.1\), npm:mux \(fixed 0.31.1\)) - [source](https://github.com/advisories/GHSA-jc59-wq3q-r794)
- **GHSA-m29p-c7xq-xwj3** HIGH - Forge: X.509 name constraints of a trust anchor not applied when the chain ends in a self-issued certificate (npm:node-forge \(fixed 1.4.5\)) - [source](https://github.com/advisories/GHSA-m29p-c7xq-xwj3)
- ...and 9 more (see the source).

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
| CISA Known Exploited Vulnerabilities | OK | 4 | catalog 2026.12.29 |
| NVD \(new CVEs\) | OK | 68 | 817 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 50 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 34 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 893 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
