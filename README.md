# Security report 2026-12-11

Generated 2026-12-11 21:59 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (12)

- **CVE-2026-97047** UNSCORED - A malicious backend returning a very large number of trailers could cause excessive consumption in ReverseProxy, due to inefficient trailer deduplication in the net/http server. The server now handles deduplication of l… - **watching: go** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-97047)
- **CVE-2026-97050** UNSCORED - When using the ReportErrorsWithLegacySemantics\(true\) option \(always set by encoding/json, off by default in encoding/json/v2\), a malicious input could cause decoding to construct a large number of error values, leading… - **watching: go** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-97050)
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

- **CVE-2026-0342** - Palo Alto Networks PAN-OS - Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-0342)
- **CVE-2026-105519** - Microsoft Windows - Microsoft Windows Improper Resolution of Path Equivalence Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-105519)
- **CVE-2026-136858** - JetBrains TeamCity - JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-136858)
- **CVE-2026-140097** - Vite Vite - Vite Improper Encoding or Escaping of Output Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140097)
- **CVE-2026-147577** - Fortinet FortiAnalyzer and FortiManager - Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-147577)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-97047** UNSCORED - A malicious backend returning a very large number of trailers could cause excessive consumption in ReverseProxy, due to inefficient trailer deduplication in the net/http server. The server now handles deduplication of l… - **watching: go** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-97047)
- **CVE-2026-97050** UNSCORED - When using the ReportErrorsWithLegacySemantics\(true\) option \(always set by encoding/json, off by default in encoding/json/v2\), a malicious input could cause decoding to construct a large number of error values, leading… - **watching: go** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-97050)
- **CVE-2026-125938** CVSS 9.9 CRITICAL - In Sungrow Logger1000A, the password recovery mechanism relies on hardcoded cryptographic material and predictable inputs. An attacker with knowledge of device-specific information may be able to generate valid password… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-125938)
- **CVE-2026-136494** CVSS 9.9 CRITICAL - PostgreSQL Anonymizer contains a vulnerability that allows any login role to execute arbitrary code with the privileges of the PostgreSQL superuser who installed the extension. The eight anon.pseudo\_\*\(\) pseudonymization… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-136494)
- **CVE-2026-136498** CVSS 9.9 CRITICAL - PostgreSQL Anonymizer provides SECURITY DEFINER functions, owned by the role that installed the extension and executable by PUBLIC, that use unqualified type casts: anon.hash\(\) and anon.random\_hash\(\) cast to BYTEA in an… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-136498)
- **CVE-2026-137009** CVSS 9.9 CRITICAL - Hestia Control Panel is a lightweight and powerful control panel for the modern web. From 1.9.0 until 1.9.8, an authenticated non-admin HestiaCP user can supply crafted snapshot or restore-target values to web/schedule/… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-137009)
- **CVE-2026-84979** CVSS 9.9 CRITICAL - Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.5, an authenticated low-privilege HestiaCP user can submit a cron command that bin/v-add-cron-job processes with an unquo… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-84979)
- **CVE-2026-84981** CVSS 9.9 CRITICAL - Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.5, an authenticated HestiaCP user can store crafted values in cron.conf, DNS TXT records, or mail forward addresses that… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-84981)
- **CVE-2026-84984** CVSS 9.9 CRITICAL - Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.7, a low-privilege HestiaCP user can create a quote-bearing directory path and store it in the CUSTOM\_DOCROOT, CUSTOM\_PHP… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-84984)
- **CVE-2026-141082** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in Ruben Garcia AutomatorWP automatorwp allows Object Injection.This issue affects AutomatorWP: from n/a before 6.1.6. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141082)
- **CVE-2026-141170** CVSS 9.8 CRITICAL - Server-side template injection in the FreeMarker-based e-mail rendering of Magnolia DX Core and Magnolia CMS Community Edition allows an unauthenticated remote attacker to execute arbitrary code on the server by submitt… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141170)
- **CVE-2026-143984** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in add-ons.org PDF for WPForms pdf-for-wpforms allows Object Injection.This issue affects PDF for WPForms: from n/a before 7.2.1. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-143984)
- **CVE-2026-143989** CVSS 9.8 CRITICAL - Incorrect Privilege Assignment vulnerability in Jonathan Daggerhart OpenID Connect Generic Client daggerhart-openid-connect-generic allows Privilege Escalation.This issue affects OpenID Connect Generic Client: from n/a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-143989)
- **CVE-2026-144010** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in Streamline CartBounty – Save and recover abandoned carts for WooCommerce woo-save-abandoned-carts allows Object Injection.This issue affects CartBounty – Save and recov… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144010)
- **CVE-2026-144012** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in Icegram Icegram Collect icegram-rainmaker allows Object Injection.This issue affects Icegram Collect: from n/a before 1.3.23. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144012)
- **CVE-2026-144041** CVSS 9.8 CRITICAL - Deserialization of Untrusted Data vulnerability in QuantumCloud Conversational Forms for ChatBot conversational-forms allows Object Injection.This issue affects Conversational Forms for ChatBot: from n/a before 1.5.4. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144041)
- **CVE-2026-144346** CVSS 9.8 CRITICAL - The JetAppointment \(jet-appointments-booking\) plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 2.5.3 via deserialization of untrusted input in the appointment booking subm… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144346)
- **CVE-2026-84976** CVSS 9.8 CRITICAL - Hestia Control Panel is a lightweight and powerful control panel for the modern web. From 1.9.0 until 1.9.6, when the web terminal is enabled, an unauthenticated attacker can place a user\|s: serialized field marker in a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-84976)
- **CVE-2026-96779** CVSS 9.8 CRITICAL - NewClaw is a local-first cognitive assistant with persistent semantic memory, native tool calling, provider fallback, and a web dashboard. Prior to 2.0.1, the dashboard signs and verifies session tokens in src/dashboard… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-96779)
- **CVE-2026-125936** CVSS 9.5 CRITICAL - In Sungrow Logger1000A, a privileged service account uses a predictable password-generation mechanism. If the account is enabled, an attacker may be able to derive valid credentials and obtain unauthorized access to the… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-125936)
- **CVE-2026-123004** CVSS 9.4 CRITICAL - A path traversal vulnerability exists in the profile import functionality that could allow an authenticated administrator to achieve arbitrary code execution with elevated privileges on Windows systems. The vulnerabilit… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-123004)
- **CVE-2026-150314** CVSS 9.4 CRITICAL - Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted clients, incus-user local users, or OCI image authors to execute code as host root by injecting environment variables into the priv… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150314)
- **CVE-2026-150315** CVSS 9.4 CRITICAL - Incus from 6.0.0 before 6.0.8 contains a configuration injection vulnerability that allows restricted clients to inject liblxc directives by placing line breaks in instance configuration keys or values. Attackers can em… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150315)
- **CVE-2026-150319** CVSS 9.4 CRITICAL - Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted project users to mount attacker-built filesystems over any host path by importing a filesystem stream declared as block content. At… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150319)
- **CVE-2026-150320** CVSS 9.4 CRITICAL - Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted project users to read and write host devices by opening device nodes through the root file transfer helper. Attackers can import im… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-150320)
- ...and 29 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-c84m-p8px-4wpx** CRITICAL - Spiral Framework: Session id path traversal in spiral/session leading to arbitrary file write (composer:spiral/framework \(fixed 3.13.1\), composer:spiral/framework \(fixed 3.17.1\), composer:spiral/session \(fixed 3.13.1\), composer:spiral/session \(fixed 3.17…) - [source](https://github.com/advisories/GHSA-c84m-p8px-4wpx)
- **GHSA-r7g8-78wq-m666** CRITICAL - Kubeflow Model Registry allows cross-tenant access through an overly broad Istio authorization policy (go:github.com/kubeflow/hub \(fixed 0.3.11\)) - [source](https://github.com/advisories/GHSA-r7g8-78wq-m666)
- **GHSA-xx8h-gw9m-m95p** CRITICAL - Kargo: Privilege escalation via Generic Resource Creation API Endpoints (go:github.com/akuity/kargo \(fixed 1.9.10\), go:github.com/akuity/kargo \(fixed 1.10.9\), go:github.com/akuity/kargo \(fixed 1.11.12\)) - [source](https://github.com/advisories/GHSA-xx8h-gw9m-m95p)
- **GHSA-33x2-jv8j-4cxv** HIGH - Kanban: Command Execution via \`runCommand\` API is possible through DNS Rebinding (npm:kanban \(fixed 0.1.66\)) - [source](https://github.com/advisories/GHSA-33x2-jv8j-4cxv)
- **GHSA-55x7-cxhh-m8j3** HIGH - DevGuard: Path traversal in in-toto supply-chain link upload allows authenticated project members to write arbitrary files on the DevGuard server (go:github.com/l3montree-dev/devguard \(fixed 1.8.0\)) - [source](https://github.com/advisories/GHSA-55x7-cxhh-m8j3)
- **GHSA-88pj-cgpg-492r** HIGH - Bracex: Denial of Service via Uncontrolled Recursion When Gathering Literals (pip:bracex \(fixed 2.7\)) - [source](https://github.com/advisories/GHSA-88pj-cgpg-492r)
- **GHSA-f5rx-pv38-28f9** HIGH - Bracex: Denial of Service via Exponential-Time Backtracking on Unbalanced Braces (pip:bracex \(fixed 3.0\)) - [source](https://github.com/advisories/GHSA-f5rx-pv38-28f9)
- **GHSA-g5mh-6738-qgh9** HIGH - sdns: CD-bit query poisons shared cache - Bogus records served to validating \(CD=0\) clients (go:github.com/semihalev/sdns \(fixed 1.7.3\)) - [source](https://github.com/advisories/GHSA-g5mh-6738-qgh9)
- **GHSA-h8xp-g5cq-35xw** HIGH - Braintrust: Claude Agent SDK instrumentation may record API keys in Braintrust trace metadata (npm:braintrust \(fixed 3.23.1\)) - [source](https://github.com/advisories/GHSA-h8xp-g5cq-35xw)
- **GHSA-hvvp-67p3-j379** HIGH - FrontMCP: Transparent JWT Issuer and Audience Validation Bypass in \`@​frontmcp/auth\` and \`@​frontmcp/sdk\` (npm:@​frontmcp/auth \(fixed 1.5.4\), npm:@​frontmcp/sdk \(fixed 1.5.4\)) - [source](https://github.com/advisories/GHSA-hvvp-67p3-j379)
- **GHSA-m735-6r63-9h7q** HIGH - OpenA2A AIM: Delegation verification does not enforce the signed expiry window \(expired delegations verify as valid\) (npm:@​opena2a/aim-sdk \(fixed 1.0.3\)) - [source](https://github.com/advisories/GHSA-m735-6r63-9h7q)
- **GHSA-mqfw-f48p-2vc8** HIGH - sdns: Ghost-domain attack with prefetch after parent delegation withdrawal (go:github.com/semihalev/sdns \(fixed 1.7.3\)) - [source](https://github.com/advisories/GHSA-mqfw-f48p-2vc8)
- **GHSA-q3p5-v4g2-85hm** HIGH - Bracex: Denial of Service via Omission of Empty Comma-Slot Counting (pip:bracex \(fixed 2.7\)) - [source](https://github.com/advisories/GHSA-q3p5-v4g2-85hm)
- **GHSA-qh3v-q696-68m4** HIGH - middleware-if-unless: Route Cache Collision Enables Authentication Middleware Bypass (npm:middleware-if-unless \(fixed 1.6.1\)) - [source](https://github.com/advisories/GHSA-qh3v-q696-68m4)
- **GHSA-xwg7-7579-vg67** HIGH - Braintrust: LiteLLM instrumentation may record provider credentials in Braintrust trace metadata (pip:braintrust \(fixed 0.28.0\)) - [source](https://github.com/advisories/GHSA-xwg7-7579-vg67)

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
| CISA Known Exploited Vulnerabilities | OK | 5 | catalog 2026.12.11 |
| NVD \(new CVEs\) | OK | 54 | 419 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 19 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 15 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 890 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
