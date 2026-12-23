# Security report 2026-12-23

Generated 2026-12-23 12:21 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (12)

- **CVE-2026-7369** CVSS 8.7 HIGH - PHP HR 13.7.9 contains an unrestricted file upload vulnerability in the profile\_picture field of the team/edit\_submit/{id} profile update endpoint, which does not validate the extension or content of uploaded files and… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-7369)
- **CVE-2026-156287** CVSS 7.7 HIGH - The deprecated sandbox tag and the deprecated sandboxed argument of the include\(\) function enabled the sandbox with a single flag. Every render of the environment shared that flag, and leaving the tag or the function cl… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156287)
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

- **CVE-2026-138442** - ServiceNow ServiceNow AI Platform - ServiceNow AI Platform Unsafe Reflection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-138442)
- **CVE-2026-145459** - Apple iOS and iPadOS - Apple iOS and iPadOS SQL Injection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145459)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-7369** CVSS 8.7 HIGH - PHP HR 13.7.9 contains an unrestricted file upload vulnerability in the profile\_picture field of the team/edit\_submit/{id} profile update endpoint, which does not validate the extension or content of uploaded files and… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-7369)
- **CVE-2026-156287** CVSS 7.7 HIGH - The deprecated sandbox tag and the deprecated sandboxed argument of the include\(\) function enabled the sandbox with a single flag. Every render of the environment shared that flag, and leaving the tag or the function cl… - **watching: php** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156287)
- **CVE-2026-102659** CVSS 10.0 CRITICAL - Pheditor is a single-file editor and file manager written in PHP. In versions 2.0.1 and earlier, Pheditor's forced password-change flow checks whether the stored administrator password is still the default but does not… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-102659)
- **CVE-2026-102738** CVSS 10.0 CRITICAL - NPMplus is a fork of Nginx Proxy Manager with expanded features. In versions 2025-12-29-b1 up to but not including 2026-07-23-r1, inconsistent trailing slashes in the nginx alias for the local avatar cache allow an unau… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-102738)
- **CVE-2026-119015** CVSS 9.9 CRITICAL - Adobe Experience Manager Forms is affected by an Improper Control of Generation of Code \('Code Injection'\) vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-119015)
- **CVE-2026-119016** CVSS 9.9 CRITICAL - Adobe Experience Manager Forms is affected by a Deserialization of Untrusted Data vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attacker could exploit t… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-119016)
- **CVE-2026-121278** CVSS 9.9 CRITICAL - Adobe Experience Manager is affected by an Improper Limitation of a Pathname to a Restricted Directory \('Path Traversal'\) vulnerability that could result in arbitrary code execution in the context of the current user. A… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-121278)
- **CVE-2026-156546** CVSS 9.9 CRITICAL - A flaw was found in the OpenStack meta-operator. The operator reconciles its namespaced OpenStack custom resource from any namespace on the cluster and identifies the single authoritative instance by resource name alone… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156546)
- **CVE-2026-158189** CVSS 9.9 CRITICAL - Source review identified potential privilege escalation during Multicluster Global Hub initialization. A tenant-created MulticlusterGlobalHub or MulticlusterGlobalHubAgent can be selected as the singleton instance and c… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158189)
- **CVE-2026-158192** CVSS 9.9 CRITICAL - Source review identified potential unauthenticated cross-namespace access through Agent Sandbox's router. In the reviewed allow-all configuration, a caller able to reach the router can name another tenant's sandbox and… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158192)
- **CVE-2026-127107** CVSS 9.8 CRITICAL - Improper isolation or compartmentalization, Improper neutralization of special elements used in an expression language statement \('expression language injection'\) vulnerability in Apache Syncope. An administrator with a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-127107)
- **CVE-2026-133008** CVSS 9.8 CRITICAL - Unrestricted upload of file with dangerous type vulnerability in Yordam Bilişim Teknoloji Dan. Eğit. Ve Elekt. Sist. San. Tic. A.Ş. Yordam Medya Arşiv Yönetim Otomasyonu allows Upload a Web Shell to a Web Server. This i… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-133008)
- **CVE-2026-135104** CVSS 9.8 CRITICAL - Improper neutralization of special elements used in a Cypher query vulnerability in Apache Syncope with Neo4j persistence. When a search value ends with a backslash, the character escapes the closing double quote in the… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-135104)
- **CVE-2026-146269** CVSS 9.8 CRITICAL - In the Linux kernel, the following vulnerability has been resolved: smb: client: don't use server-&gt;smbd\_conn without a reference or lock smbd\_get\_parameters\(\), smbd\_register\_mr\(\) and smbd\_debug\_proc\_show\(\) used server-&gt;… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146269)
- **CVE-2026-67467** CVSS 9.8 CRITICAL - NVIDIA Dynamo for Linux contains a vulnerability where an unauthenticated network attacker could cause deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, data tam… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-67467)
- **CVE-2026-156447** CVSS 9.6 CRITICAL - The file transfer service of Yealink Devices does not enforce path scope restrictions. An actor with valid credentials may read sensitive device information or overwrite files accessible within the privilege scope of th… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156447)
- **CVE-2026-157312** CVSS 9.4 CRITICAL - Proxmox VE spiceterm before 3.4.3 contains an integer overflow in init\_spiceterm\(\) that allows users with VM.Console permission to overflow the heap by sending unclamped terminal dimensions. Attackers can send a crafted… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-157312)
- **CVE-2026-157999** CVSS 9.4 CRITICAL - AMHandlers provides resource handlers for the FABRIC testbed. From version 1.5.0 through 2.0.2, its CPU pinning and NUMA tuning operational actions pass caller-supplied values to an Ansible shell task without adequate v… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-157999)
- **CVE-2026-158251** CVSS 9.4 CRITICAL - Proxmox VE libpve-network-api-perl before 1.6.16 contains an OS command injection vulnerability that allows SDN administrators to execute root commands by abusing inconsistent subnet identifier parsing. Attackers holdin… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-158251)
- **CVE-2026-113805** CVSS 9.3 CRITICAL - Deserialization of untrusted data in the LabelArchive handler \(AXInterface.LabelArchive.StringToObject\) in Nextworld ScanWorkX 7.13.0.1 on Windows allows an unauthenticated remote attacker to execute arbitrary code in t… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-113805)
- **CVE-2026-139968** CVSS 9.3 CRITICAL - Movable Type contains a code injection vulnerability, which may allow a remote unauthenticated attacker to execute arbitrary Perl code. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-139968)
- **CVE-2026-146670** CVSS 9.3 CRITICAL - Missing authentication in the WebAuthn/FIDO2 REST API of Evidian Web Access Manager \(WAM\) in both on-premise and SaaS deployments. A remote attacker could register an attacker-controlled FIDO2 authenticator on an arbitr… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146670)
- **CVE-2026-149110** CVSS 9.3 CRITICAL - Perforce Helix Authentication Service \(HAS\) 2021.2 through 2026.1 uses a sample private key that ships with the product and is publicly available as its default SAML identity provider signing key. This applies when SAML… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-149110)
- **CVE-2026-155101** CVSS 9.3 CRITICAL - A Unicode case-handling mismatch in the password reset feature of MongoDB Ops Manager lets an unauthenticated party, on installations where self-registration is enabled \(the default\), set the password of another local u… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-155101)
- **CVE-2026-156354** CVSS 9.3 CRITICAL - A flaw has been found in D-Link DCS-933L 1.14.11. This affects the function landap\_change\_idpassword of the component lanconfig. This manipulation causes os command injection. The attack can be initiated remotely. The e… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-156354)
- ...and 39 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-5hgj-6j53-p729** CRITICAL - OpenAM: Groovy script sandbox escape leads to authenticated RCE (maven:org.openidentityplatform.openam:openam-scripting \(fixed 16.1.2\)) - [source](https://github.com/advisories/GHSA-5hgj-6j53-p729)
- **GHSA-6454-5x88-m6jw** CRITICAL - vm2 host Promise species handling allows sandbox escape (npm:vm2 \(fixed 3.12.1\)) - [source](https://github.com/advisories/GHSA-6454-5x88-m6jw)
- **GHSA-cj6c-8r52-wgg4** CRITICAL - AbstractIntegratedModule: Pickle loads Security Vulnerability in the P2P Layer (pip:AbstractIntegratedModule) - [source](https://github.com/advisories/GHSA-cj6c-8r52-wgg4)
- **GHSA-f4gj-9m66-8rcx** CRITICAL - OpenAM has remote code execution via XACML policy import (maven:org.openidentityplatform.openam:openam-entitlements \(fixed 16.1.2\)) - [source](https://github.com/advisories/GHSA-f4gj-9m66-8rcx)
- **GHSA-j89j-5m6r-cr2q** CRITICAL - vm2: Sandbox escape to host RCE via nullish this-receiver on non-strict host function (npm:vm2 \(fixed 3.12.1\)) - [source](https://github.com/advisories/GHSA-j89j-5m6r-cr2q)
- **GHSA-jg5c-8mvg-5wph** CRITICAL - pnpm v12 global-virtual-store escape: dependency manifest version path traversal writes files outside the store (npm:pnpm \(fixed 12.10.0\)) - [source](https://github.com/advisories/GHSA-jg5c-8mvg-5wph)
- **GHSA-26xg-pprf-xrpv** HIGH - zeep: XML Signature Wrapping in WS-Security signature verification (pip:zeep \(fixed 5.0.0\)) - [source](https://github.com/advisories/GHSA-26xg-pprf-xrpv)
- **GHSA-42h4-gpjh-8xhf** HIGH - domutils: Many nodes from deeply nested or wide documents cause excessive CPU use in removeSubsets\(\) (npm:domutils \(fixed 4.1.0\)) - [source](https://github.com/advisories/GHSA-42h4-gpjh-8xhf)
- **GHSA-4pqj-3c56-5fqq** HIGH - OpenClaw : Workspace dotenv files could override provider credentials (npm:openclaw \(fixed 2026.5.28\)) - [source](https://github.com/advisories/GHSA-4pqj-3c56-5fqq)
- **GHSA-4wvr-f35r-f8w4** HIGH - OpenClaw : message.action could trust spoofed requester provenance (npm:openclaw \(fixed 2026.7.1\)) - [source](https://github.com/advisories/GHSA-4wvr-f35r-f8w4)
- **GHSA-56qh-7rgp-wfgr** HIGH - mcp-shell-server: Allowlisted \`git\` permits arbitrary command execution via unfiltered \`git -c\` config keys \(core.fsmonitor, diff.external\) (pip:mcp-shell-server \(fixed 1.1.2\)) - [source](https://github.com/advisories/GHSA-56qh-7rgp-wfgr)
- **GHSA-5mrc-77hj-xjxv** HIGH - OpenClaw: Workspace Cloud SDK arguments could execute code during Gmail setup (npm:openclaw \(fixed 2026.8.1\)) - [source](https://github.com/advisories/GHSA-5mrc-77hj-xjxv)
- **GHSA-6746-99mh-37fc** HIGH - axios: Prototype-polluted unsubscribe causes an uncaught exception in fetch signal cleanup (npm:axios \(fixed 1.21.0\)) - [source](https://github.com/advisories/GHSA-6746-99mh-37fc)
- **GHSA-67qx-9g9r-35qr** HIGH - domutils: Nested feed items multiply media objects in getFeed\(\) (npm:domutils \(fixed 4.1.0\)) - [source](https://github.com/advisories/GHSA-67qx-9g9r-35qr)
- **GHSA-6v4p-4w5x-9fp2** HIGH - suricata-update: rule archive path traversal allows arbitrary file write (pip:suricata-update \(fixed 1.3.8\)) - [source](https://github.com/advisories/GHSA-6v4p-4w5x-9fp2)
- **GHSA-8xxh-v4vc-qvm4** HIGH - OpenClaw : Cron tool could accept mixed-case command payloads (npm:openclaw \(fixed 2026.7.1\)) - [source](https://github.com/advisories/GHSA-8xxh-v4vc-qvm4)
- **GHSA-cmj4-5g24-pp37** HIGH - svglib: Unbounded Recursive Fragment Expansion and Exponential DoS via Internal &lt;image href="#​..."&gt; Vector References in SvgRenderer.renderNode\(\) (pip:svglib \(fixed 2.5.0\)) - [source](https://github.com/advisories/GHSA-cmj4-5g24-pp37)
- **GHSA-crg9-c62w-j2p5** HIGH - OpenClaw : OpenShell filesystem mutations could race path validation (npm:openclaw \(fixed 2026.7.1\)) - [source](https://github.com/advisories/GHSA-crg9-c62w-j2p5)
- **GHSA-f3h5-h6ch-chp2** HIGH - KeyGuard Express has cross-tenant authorization bypass in org-scoped admin tokens (npm:keyguard-express \(fixed 0.4.0\)) - [source](https://github.com/advisories/GHSA-f3h5-h6ch-chp2)
- **GHSA-mc5p-3gj7-h877** HIGH - es-toolkit \`compat\` \`template\` compiles attacker-controlled options into executable source \(three injection sites\) (npm:es-toolkit \(fixed 1.53.1\)) - [source](https://github.com/advisories/GHSA-mc5p-3gj7-h877)
- **GHSA-q57w-g8rw-8595** HIGH - Snowflake drivers: Workload identity attestation generated before login host validation (npm:snowflake-sdk \(fixed 3.3.0\), pip:snowflake-connector-python \(fixed 4.7.3\), maven:net.snowflake:snowflake-jdbc \(fixed 4.3.4\), maven:net.snowflake:snowflake-…) - [source](https://github.com/advisories/GHSA-q57w-g8rw-8595)
- **GHSA-q747-mqgr-4gh7** HIGH - better-auth: Phone numbers can be claimed before they are verified (npm:better-auth \(fixed 1.7.16\), npm:better-auth \(fixed 1.8.0-beta.5\)) - [source](https://github.com/advisories/GHSA-q747-mqgr-4gh7)
- **GHSA-vxwm-8m4v-3m2w** HIGH - pypdf allows excessive memory use through crafted CMap entries (pip:pypdf \(fixed 7.2.0\)) - [source](https://github.com/advisories/GHSA-vxwm-8m4v-3m2w)
- **GHSA-x439-jhfh-v9x2** HIGH - chrome-devtools-axi: DNS rebinding against the unauthenticated local bridge yields full control of the user's Chrome session via arbitrary CDP commands (npm:chrome-devtools-axi \(fixed 0.1.27\)) - [source](https://github.com/advisories/GHSA-x439-jhfh-v9x2)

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
| CISA Known Exploited Vulnerabilities | OK | 2 | catalog 2026.12.22 |
| NVD \(new CVEs\) | OK | 64 | 1429 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 51 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 24 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 892 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
