# Security report 2026-12-05

Generated 2026-12-05 14:25 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (11)

- **CVE-2026-144962** CVSS 8.6 HIGH - Nginx UI from 2.4.1 before 2.9.2 contains a directive denylist bypass in internal/config/validation.go that allows authenticated users with configuration write access to smuggle blocked directives by placing them after… - **watching: nginx** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144962)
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

- **CVE-2026-139934** - Microsoft Azure API Management \(APIM\) - Microsoft Azure API Management Incorrect Authorization Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-139934)
- **CVE-2026-80325** - Ping Identity PingIDM - Ping Identity PingIDM Incorrect Permission Assignment for Critical Resource Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-80325)
- **CVE-2026-80326** - Ping Identity PingIDM - Ping Identity PingIDM Improper Preservation of Permissions Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-80326)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-144962** CVSS 8.6 HIGH - Nginx UI from 2.4.1 before 2.9.2 contains a directive denylist bypass in internal/config/validation.go that allows authenticated users with configuration write access to smuggle blocked directives by placing them after… - **watching: nginx** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144962)
- **CVE-2026-45262** CVSS 9.9 CRITICAL - FacturaScripts is an open source accounting and invoicing software. Prior to version 2026.2, Core/Where.php::sqlColumn\(\) exempts any field name that contains both \( and \) from identifier escaping. The two API filter bui… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-45262)
- **CVE-2026-77526** CVSS 9.9 CRITICAL - FacturaScripts is an open source accounting and invoicing software. From version 2025 to before version 2026.3, FacturaScripts\\Core\\UploadedFile::move\($destiny, $destinyName\) concatenates $destiny and $destinyName witho… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-77526)
- **CVE-2026-136071** CVSS 9.8 CRITICAL - Incorrect Privilege Assignment vulnerability in Tim's Solutions Tim’s Nextcloud SSO OAuth2 tims-nextcloud-sso-oauth2 allows Privilege Escalation.This issue affects Tim’s Nextcloud SSO OAuth2: from n/a before 2.1.0. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-136071)
- **CVE-2026-138520** CVSS 9.8 CRITICAL - Improper Control of Filename for Include/Require Statement in PHP Program \('PHP Remote File Inclusion'\) vulnerability in e4jvikwp VikBooking Hotel Booking Engine &amp; PMS vikbooking allows PHP Local File Inclusion.This iss… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138520)
- **CVE-2026-138540** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in Gravity Wiz GP Populate Anything gp-populate-anything allows Object Injection.This issue affects GP Populate Anything: from 2.1.40 through 2.1.83. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138540)
- **CVE-2026-140992** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in ThemeREX Flexify flexify allows Object Injection.This issue affects Flexify: from n/a before 1.0.8. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140992)
- **CVE-2026-141047** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in Tribulant Software Newsletters newsletters-lite allows Object Injection.This issue affects Newsletters: from n/a before 4.18.3. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141047)
- **CVE-2026-141050** CVSS 9.8 CRITICAL - Improper Control of Filename for Include/Require Statement in PHP Program \('PHP Remote File Inclusion'\) vulnerability in Tangible Inc. Loops &amp; Logic tangible-loops-and-logic allows PHP Local File Inclusion.This issue af… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141050)
- **CVE-2026-142640** CVSS 9.8 CRITICAL - The FireBox – WooCommerce Popup Builder, Exit Intent Popup, Email Optin &amp; Cart Abandonment plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and includi… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-142640)
- **CVE-2026-142685** CVSS 9.8 CRITICAL - The Essential Widgets plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 3.2.1 This is due to the \`ew\_tags\_render\_shortcode\(\)\` function in… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-142685)
- **CVE-2026-115523** CVSS 9.4 CRITICAL - Improper authorization in the legacy push-publishing endpoint and environment management actions, combined with missing file name validation in the push-publish bundle receiver, in dotCMS versions from at least 4.1.0 up… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-115523)
- **CVE-2026-126099** CVSS 9.4 CRITICAL - The Velocity template sandbox \(SecureIntrospectorImpl\) in dotCMS through 26.11.03-01, and in the 25.07 LTS line, did not stop templates from reaching servlet container internals through the request and session objects.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-126099)
- **CVE-2026-129109** CVSS 9.4 CRITICAL - Calico installations managed by the Tigera Operator install a FlexVolume driver \(nodeagent\~uds/uds\) on every Linux node by default, and the kubelet runs this driver as root on the host whenever a pod mounts a volume tha… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-129109)
- **CVE-2026-141060** CVSS 9.4 CRITICAL - Improper Control of Generation of Code \('Code Injection'\) vulnerability in OnTheGoSystems WooCommerce Multilingual &amp; Multicurrency woocommerce-multilingual allows Code Injection.This issue affects WooCommerce Multilingu… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141060)
- **CVE-2026-145025** CVSS 9.4 CRITICAL - Grav API plugin before 1.1.21 validates the client-supplied admin\_base\_url or Origin header with PHP parse\_url\(\) but places the raw string in password reset links, so a backslash-containing URL passes the host check whi… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145025)
- **CVE-2026-145039** CVSS 9.4 CRITICAL - SiYuan before 3.8.11 contains a stored cross-site scripting vulnerability in the protyle asset picker's renderAssetList, which inserts unescaped asset filenames via innerHTML. Attackers can supply a .sy.zip import with… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145039)
- **CVE-2026-64883** CVSS 9.4 CRITICAL - Path traversal in the WebDAV interface \(DotWebdavHelper and the WebDAV temporary-file COPY and MOVE handling\) in dotCMS versions before 26.10.19-01 \(25.07.10 LTS before v21\) allows any authenticated user, including a fr… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-64883)
- **CVE-2026-64884** CVSS 9.4 CRITICAL - An incomplete restricted-class check in the Velocity template sandbox \(SecureIntrospectorImpl\) in dotCMS versions before 26.09.23-01 \(25.07.10 LTS before v21\) allows an authenticated back-end user who can run Velocity s… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-64884)
- **CVE-2026-118323** CVSS 9.3 CRITICAL - Improper neutralization of special elements used in an OS command in language-management endpoint in ZKTeco BioTime Pro versions before 2.0.2 allows remote unauthenticated attackers to execute arbitrary code via OS comm… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-118323)
- **CVE-2026-118325** CVSS 9.3 CRITICAL - Hard-coded cryptographic key and initialization vector in password reset token validation in ZKTeco BioTime Pro versions before 2.0.2 allows attackers to obtain BioTime Pro administrative access via reading sensitive co… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-118325)
- **CVE-2026-136037** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in Evgeny Viner EvoLve evolve allows Blind SQL Injection.This issue affects EvoLve: from n/a through 4.3.8. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-136037)
- **CVE-2026-138480** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in Booknetic Booknetic booknetic allows SQL Injection.This issue affects Booknetic: from n/a before 6.2.0. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138480)
- **CVE-2026-138545** CVSS 9.3 CRITICAL - Improper Neutralization of Special Elements used in an SQL Command \('SQL Injection'\) vulnerability in CRM Perks Contact Form Entries contact-form-entries allows Blind SQL Injection.This issue affects Contact Form Entrie… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138545)
- **CVE-2026-144884** CVSS 9.3 CRITICAL - A vulnerability was determined in D-Link DIR-505 1.10B02. The affected element is the function get\_input\_entries of the file webfile\_cgi.cgi of the component Web UI. Executing a manipulation can lead to stack-based buff… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144884)
- ...and 16 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-vm84-8c4p-64hx** CRITICAL - Algernon: Authorization bypass on case-insensitive filesystems (go:github.com/xyproto/algernon \(fixed 1.17.10\)) - [source](https://github.com/advisories/GHSA-vm84-8c4p-64hx)
- **GHSA-635j-qv98-9275** HIGH - Istio: istiod crash \(DoS\) via istio.io/debug XDS request with a malformed resource name (go:istio.io/istio \(fixed 0.0.0-20261106204328-1c37c1e13cf2\)) - [source](https://github.com/advisories/GHSA-635j-qv98-9275)
- **GHSA-7p2q-4xvg-vxc6** HIGH - Istio: istiod crash \(DoS\) when a ServiceEntry claims an IP-addressed waypoint's address (go:istio.io/istio \(fixed 0.0.0-20261019151659-6b4910717df4\)) - [source](https://github.com/advisories/GHSA-7p2q-4xvg-vxc6)
- **GHSA-7vw6-2xxx-fch6** HIGH - Istio: Control-plane DoS via unbounded JWKS fetch in \`RequestAuthentication\` (go:istio.io/istio \(fixed 0.0.0-20261202224451-323fcd3afbb9\)) - [source](https://github.com/advisories/GHSA-7vw6-2xxx-fch6)
- **GHSA-9239-v992-p74f** HIGH - node-tar: Denial of service via unbounded memory allocation bypassing maxDecompressionRatio (npm:tar \(fixed 8.0.0\)) - [source](https://github.com/advisories/GHSA-9239-v992-p74f)
- **GHSA-9qc3-h48f-7h96** HIGH - Vue I18n: sanitizeTranslatedHtml bypass via unterminated attribute values (npm:vue-i18n, npm:vue-i18n, npm:vue-i18n \(fixed 11.4.19\), npm:vue-i18n \(fixed 12.0.0-alpha.10\)) - [source](https://github.com/advisories/GHSA-9qc3-h48f-7h96)
- **GHSA-c8pq-854x-25q2** HIGH - Socket.IO: Engine.IO DoS via memory exhaustion (npm:engine.io \(fixed 6.6.13\)) - [source](https://github.com/advisories/GHSA-c8pq-854x-25q2)
- **GHSA-cxwg-46mx-q8hf** HIGH - Istio: Sidecar TPROXY mode: mTLS/AuthorizationPolicy bypass via stale conntrack entry (go:istio.io/istio \(fixed 0.0.0-20261107053927-dd6f272a9f0d\)) - [source](https://github.com/advisories/GHSA-cxwg-46mx-q8hf)
- **GHSA-fv38-chg5-6pg2** HIGH - PDM: A project pdm.toml can still set cache\_dir, which brings back project-controlled plugin code at pdm startup (pip:pdm \(fixed 2.29.8\)) - [source](https://github.com/advisories/GHSA-fv38-chg5-6pg2)
- **GHSA-g435-phf9-7g5m** HIGH - Istio: istiod crash \(DoS\) via an endpointless DNS ServiceEntry attached to a waypoint (go:istio.io/istio \(fixed 0.0.0-20261203004151-e22a6713da06\)) - [source](https://github.com/advisories/GHSA-g435-phf9-7g5m)
- **GHSA-jjv7-h974-mjch** HIGH - Istio: Workload identity impersonation via a mis-encoded SAN when using an external certificate signer (go:istio.io/istio \(fixed 0.0.0-20261202212950-4c5fb90c6cb8\)) - [source](https://github.com/advisories/GHSA-jjv7-h974-mjch)
- **GHSA-mp7h-j8pr-w35w** HIGH - Vue I18n: Prototype Pollution via the \`locale\` argument of \`mergeLocaleMessage\`, \`mergeDateTimeFormat\` and \`mergeNumberFormat\` (npm:vue-i18n, npm:vue-i18n \(fixed 11.4.14\), npm:vue-i18n \(fixed 12.0.0-alpha.5\), npm:petite-vue-i18n \(fixed 11.4.14\)) - [source](https://github.com/advisories/GHSA-mp7h-j8pr-w35w)
- **GHSA-mxfr-rg9v-vp3c** HIGH - websocket-driver: Server crash triggered by client sending message data in the same TCP chunk as request headers (npm:websocket-driver \(fixed 0.8.3\)) - [source](https://github.com/advisories/GHSA-mxfr-rg9v-vp3c)
- **GHSA-pgmr-8h6h-x8vv** HIGH - websocket-driver: Memory exhaustion triggered by client continuing to send message data after the server sent a Close frame (npm:websocket-driver \(fixed 0.8.3\)) - [source](https://github.com/advisories/GHSA-pgmr-8h6h-x8vv)
- **GHSA-r567-vfff-9c27** HIGH - Istio: istiod crash \(DoS\) on an xDS NACK for an unsubscribed resource type (go:istio.io/istio \(fixed 0.0.0-20261203004201-f36614deb086\)) - [source](https://github.com/advisories/GHSA-r567-vfff-9c27)
- **GHSA-rr2c-p22p-6r9r** HIGH - Istio: Ambient mode mTLS bypass via PeerAuthentication bug (go:istio.io/istio \(fixed 0.0.0-20261106211527-30de921835cb\)) - [source](https://github.com/advisories/GHSA-rr2c-p22p-6r9r)
- **GHSA-vwc3-94w5-r373** HIGH - istiod crash-loop \(DoS\) via the gateway-name pod label when Gateway API is disabled (go:istio.io/istio \(fixed 0.0.0-20261203004201-f36614deb086\)) - [source](https://github.com/advisories/GHSA-vwc3-94w5-r373)
- **GHSA-w3gc-668g-rf8f** HIGH - cross-spawn: Command injection on Windows when the command is not a plain program name or path (npm:cross-spawn \(fixed 7.1.1\), npm:cross-spawn \(fixed 6.0.8\)) - [source](https://github.com/advisories/GHSA-w3gc-668g-rf8f)
- **GHSA-w44g-8m76-8gc5** HIGH - Istio: AuthorizationPolicy method rules are bypassed over HTTP/2 by changing the method case (go:istio.io/istio \(fixed 0.0.0-20261020195841-fd5cd63c869d\)) - [source](https://github.com/advisories/GHSA-w44g-8m76-8gc5)

## Node.js releases in window

No Node.js release in the window.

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
| CISA Known Exploited Vulnerabilities | OK | 3 | catalog 2026.12.04 |
| NVD \(new CVEs\) | OK | 41 | 948 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 45 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 19 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 886 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
