# Security report 2026-12-12

Generated 2026-12-12 20:46 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (10)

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

- **CVE-2026-140097** - Vite Vite - Vite Improper Encoding or Escaping of Output Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140097)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-130877** CVSS 9.9 CRITICAL - A flaw was found in external-secrets-operator. This issue allows privilege escalation when an authenticated user with permissions to manage secret resources configures provider settings that force the controller to send… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-130877)
- **CVE-2026-137009** CVSS 9.9 CRITICAL - Hestia Control Panel is a lightweight and powerful control panel for the modern web. From 1.9.0 until 1.9.8, an authenticated non-admin HestiaCP user can supply crafted snapshot or restore-target values to web/schedule/… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-137009)
- **CVE-2026-62261** CVSS 9.9 CRITICAL - Open Access Management \(OpenAM\) is an access management solution. Prior to 16.1.2, server-side Groovy script compilation permits compile-time transformations such as @​groovy.transform.ASTTest and @​Grab to execute arbitr… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-62261)
- **CVE-2026-84979** CVSS 9.9 CRITICAL - Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.5, an authenticated low-privilege HestiaCP user can submit a cron command that bin/v-add-cron-job processes with an unquo… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-84979)
- **CVE-2026-84981** CVSS 9.9 CRITICAL - Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.5, an authenticated HestiaCP user can store crafted values in cron.conf, DNS TXT records, or mail forward addresses that… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-84981)
- **CVE-2026-84984** CVSS 9.9 CRITICAL - Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.7, a low-privilege HestiaCP user can create a quote-bearing directory path and store it in the CUSTOM\_DOCROOT, CUSTOM\_PHP… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-84984)
- **CVE-2025-8387** CVSS 9.8 CRITICAL - The Zombify plugin for WordPress is vulnerable to arbitrary file uploads due to missing file type validation in the zf\_createFileFromChunks function in all versions up to, and including, 1.7.5. This makes it possible fo… - [source](https://nvd.nist.gov/vuln/detail/CVE-2025-8387)
- **CVE-2026-84976** CVSS 9.8 CRITICAL - Hestia Control Panel is a lightweight and powerful control panel for the modern web. From 1.9.0 until 1.9.6, when the web terminal is enabled, an unauthenticated attacker can place a user\|s: serialized field marker in a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-84976)
- **CVE-2026-86037** CVSS 9.8 CRITICAL - Receipt Wrangler is an application for managing receipts. Prior to 7.1.0, IMAP attachment handling in api/imap-client/imap\_client.py uses the raw MIME Content-Disposition filename in os.path.join without restricting the… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-86037)
- **CVE-2026-150428** CVSS 9.4 CRITICAL - A vulnerability has been found in ADSLR HV MB4P up to 20261112. The affected element is an unknown function of the file /var/html/webserver of the component Firmware Upload Handler. Such manipulation leads to os command… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150428)
- **CVE-2026-150514** CVSS 9.4 CRITICAL - Wollomatic socket-proxy 1.8.0 before 1.13.0 contains an incorrect authorization vulnerability that allows permitted clients to bypass the -allowbindmountfrom restriction because checkBindMountRestrictions inspects only… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150514)
- **CVE-2026-150683** CVSS 9.4 CRITICAL - Incus before 7.7.0 contains an authentication bypass vulnerability that allows restricted TLS certificate holders to impersonate other users by supplying X-Incus-forwarded-\* headers on forwarded cluster requests. Attack… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150683)
- **CVE-2026-150684** CVSS 9.4 CRITICAL - Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted CA-issued clients to bypass project restrictions when core.trust\_ca\_certificates is enabled. Attackers can delete or re-key their t… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150684)
- **CVE-2026-150703** CVSS 9.4 CRITICAL - The Postiz support bot serves the Postiz community server on Discord. Its administrator commands, its web configuration panel and its billing commands decided who may use them only by asking whether the person held the… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150703)
- **CVE-2026-77279** CVSS 9.4 CRITICAL - OpenDJ is an LDAPv3 compliant directory service. Prior to 5.1.2, the DSMLv2 SOAP gateway, opendj-dsml-servlet, dereferences attacker-supplied xsd:anyURI values server-side without a scheme allowlist, egress filtering or… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-77279)
- **CVE-2026-150421** CVSS 9.3 CRITICAL - A vulnerability was found in WAVLINK WL-WN570HA1-B and WL-WN570HA2 M\_V260622. This impacts an unknown function of the file /protocol.csp of the component Login Handler. The manipulation results in missing authentication… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150421)
- **CVE-2026-150443** CVSS 9.3 CRITICAL - tedious from 1.3.0 before 20.4.2 contains an SQL injection vulnerability that allows attackers to inject T-SQL by supplying column names containing unescaped closing brackets to BulkLoad.addColumn\(\). When applications d… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150443)
- **CVE-2026-150649** CVSS 9.3 CRITICAL - Letta through 0.16.8 contains an insecure default configuration in compose.yaml that exposes the letta\_db PostgreSQL superuser on port 5432 with default letta/letta credentials. Remote unauthenticated attackers can log… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150649)
- **CVE-2026-150504** CVSS 9.2 CRITICAL - Wizarr 2025.7.5 before 2026.12.0 contains an authentication bypass vulnerability that allows attackers knowing an admin password to skip the passkey second factor via /complete-2fa. Attackers can submit the password to… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150504)
- **CVE-2026-97386** CVSS 9.2 CRITICAL - AbstractIntegratedModule is a framework for building stateful continual-learning machine learning models optimized for edge devices. From 0.1.0 until 0.8.2, the AbstractIntegratedModule P2P socket receive path calls pic… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-97386)
- **CVE-2026-102348** CVSS 9.1 CRITICAL - NextCRM is open-source customer relationship management \(CRM\) software. Prior to 0.18.0, the /api/invoice/rossum/get-rossum-embedded-url POST endpoint insufficiently validates the rossum\_annotation\_url request parameter… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-102348)
- **CVE-2026-144982** CVSS 9.1 CRITICAL - Improper certificate validation vulnerability in elixir-mint mint allows a network attacker to impersonate any host to a client whose trust store contains an end-entity certificate, and read and modify its traffic. Mint… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144982)
- **CVE-2026-150674** CVSS 9.1 CRITICAL - better-auth 1.3.7 before 1.7.16 and 1.8.0-beta.0 before 1.8.0-beta.5 contains an authentication bypass vulnerability in the emailOTP plugin that allows unauthenticated attackers to reset victims' passwords. Attackers co… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150674)
- **CVE-2026-150675** CVSS 9.1 CRITICAL - @​better-auth/electron 1.5.0-beta.12 before 1.7.16 and 1.8.0-beta.0 before 1.8.0-beta.5 contains an authentication bypass vulnerability that lets attackers skip two-factor authentication using desktop authorization codes… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150675)
- **CVE-2026-150681** CVSS 9.0 CRITICAL - Incus before 7.7.0 contains a project restriction bypass vulnerability in AllowProfileUpdate and allowInstanceUpdate that allows restricted project users to store blocked configuration by exploiting a rename race. Attac… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150681)
- ...and 1 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-4jrm-58g5-fxfv** CRITICAL - MsQuic use-after-free in NEWCONNECTIONID processing allows remote code execution (nuget:microsoft.native.quic.msquic.schannel \(fixed 2.5.14\), nuget:microsoft.native.quic.msquic.openssl \(fixed 2.5.14\), nuget:microsoft.native.quic.msquic.schan…) - [source](https://github.com/advisories/GHSA-4jrm-58g5-fxfv)
- **GHSA-hmvv-g278-4x95** CRITICAL - Convex-dev/auth: Account takeover via verification-code brute force (npm:@​convex-dev/auth \(fixed 0.0.98\)) - [source](https://github.com/advisories/GHSA-hmvv-g278-4x95)
- **GHSA-xgmw-vgg5-rr4v** CRITICAL - Microsoft Security Advisory CVE-2026-135352 - Microsoft QUIC Remote Code Execution Vulnerability (nuget:Microsoft.NETCore.App.Runtime.win-arm64 \(fixed 10.0.16\), nuget:Microsoft.NETCore.App.Runtime.win-x64 \(fixed 10.0.16\), nuget:Microsoft.NETCore.App.Runtime…) - [source](https://github.com/advisories/GHSA-xgmw-vgg5-rr4v)
- **GHSA-xv5j-cwgj-22r4** CRITICAL - CircleCI MCP Server: Remote transport serves to unauthenticated non-browser clients when request auth is disabled \(Host/Origin bypass\) (npm:@​circleci/mcp-server-circleci \(fixed 0.19.2\)) - [source](https://github.com/advisories/GHSA-xv5j-cwgj-22r4)
- **GHSA-3422-566c-6jgv** HIGH - d9: Unauthenticated persistent Denial of Service via prototype pollution in the \`deep\` query parameter (npm:@​wbce-d9/api \(fixed 12.9.1\), npm:@​wbce-d9/directus9 \(fixed 12.0.29\)) - [source](https://github.com/advisories/GHSA-3422-566c-6jgv)
- **GHSA-4pxc-9x5p-39fc** HIGH - CircleCI MCP Server: Path Traversal / Arbitrary File Write (npm:@​circleci/mcp-server-circleci \(fixed 0.19.1\)) - [source](https://github.com/advisories/GHSA-4pxc-9x5p-39fc)
- **GHSA-8hq6-r8cw-gqwh** HIGH - Snipe-IT: FMCS tenant isolation bypass for company-less users — regression of GHSA-jqgw-vpjc-86fc via Company::isCurrentUserHasAccess\(\) (composer:snipe/snipe-it \(fixed 8.8.0\)) - [source](https://github.com/advisories/GHSA-8hq6-r8cw-gqwh)
- **GHSA-g5c8-w9fp-h5vm** HIGH - convex-helpers stream and paginator cursors can bypass index range constraints (npm:convex-helpers \(fixed 0.1.127\)) - [source](https://github.com/advisories/GHSA-g5c8-w9fp-h5vm)
- **GHSA-gxhm-8569-26mq** HIGH - DevGuard: Cross-tenant webhook hijacking and deletion: missing organization-ownership check on webhook update/delete (go:github.com/l3montree-dev/devguard \(fixed 1.9.1\)) - [source](https://github.com/advisories/GHSA-gxhm-8569-26mq)
- **GHSA-hwp8-w8pv-xq8f** HIGH - go-openapi swag: Uncontrolled resource consumption via YAML anchor/alias expansion in YAMLToJSON \("billion laughs"\) \(DoS\) (go:github.com/go-openapi/swag/yamlutils \(fixed 0.27.1\)) - [source](https://github.com/advisories/GHSA-hwp8-w8pv-xq8f)
- **GHSA-p8mc-r577-q897** HIGH - convex: Cross-origin exposure of anonymous deployment keys enables local code execution (npm:convex \(fixed 1.41.0\)) - [source](https://github.com/advisories/GHSA-p8mc-r577-q897)
- **GHSA-qw8j-4xj7-6f28** HIGH - convex: DNS rebinding can execute code on a developer’s computer in anonymous mode (npm:convex \(fixed 1.48.0\)) - [source](https://github.com/advisories/GHSA-qw8j-4xj7-6f28)
- **GHSA-vj8w-6ggc-jp53** HIGH - d9: Directus is vulnerable to denial of service through unauthenticated Argon2 hash utility endpoints (npm:@​wbce-d9/api \(fixed 12.9.1\), npm:@​wbce-d9/directus9 \(fixed 12.0.29\)) - [source](https://github.com/advisories/GHSA-vj8w-6ggc-jp53)
- **GHSA-x6rf-prwv-q8pp** HIGH - d9: Denial of service via image-transform endpoint accepting unvalidated target dimensions (npm:@​wbce-d9/api \(fixed 12.9.1\), npm:@​wbce-d9/directus9 \(fixed 12.0.29\)) - [source](https://github.com/advisories/GHSA-x6rf-prwv-q8pp)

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
| CISA Known Exploited Vulnerabilities | OK | 1 | catalog 2026.12.11 |
| NVD \(new CVEs\) | OK | 26 | 280 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 30 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 14 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 890 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
