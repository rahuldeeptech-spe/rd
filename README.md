# Security report 2026-12-09

Generated 2026-12-09 18:59 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

## Needs attention (14)

- **CVE-2026-126533** CVSS 8.8 HIGH - A security issue was discovered in Kubernetes where an authenticated user who can create resources and control Services, Pods, or Nodes may be able to obtain the kube-controller-manager garbage collector's service accou… - **watching: kubernetes** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-126533)
- **CVE-2026-124275** CVSS 8.0 HIGH - A security issue was discovered in Kubernetes where an authenticated user who can create or update a CustomResourceDefinition, and read its custom resources, may be able to execute arbitrary code as the kube-apiserver p… - **watching: kubernetes** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-124275)
- **CVE-2026-143941** CVSS 7.5 HIGH - A use-after-free in Node.js HTTP/2 file responses lets a remote, unauthenticated client crash a server that uses stream.respondWithFD\(\). FileHandle::ReadStart\(\) hands the in-flight read to the libuv thread pool, but the… - **watching: node.js** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-143941)
- **CVE-2026-143948** CVSS 7.5 HIGH - A denial of service in Node.js crypto lets a remote attacker block the event loop by supplying a PEM public key that carries Proc-Type: 4,ENCRYPTED and DEK-Info headers. When parsing PUBLIC KEY, RSA PUBLIC KEY and CERTI… - **watching: node.js** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-143948)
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

- **CVE-2026-131530** - Cisco Secure Email Gateway - Cisco Secure Email Gateway Improper Neutralization of Directives in Dynamically Evaluated Code Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-131530)
- **CVE-2026-142748** - Microsoft .NET Framework - Microsoft .NET Framework Code Injection Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-142748)
- **CVE-2026-144435** - F5 AI Guardrails and Red Team - F5 AI Guardrails and Red Team Server-Side Request Forgery Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144435)
- **CVE-2026-145717** - F5 BIG-IP APM - F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code \('Eval Injection'\) Vulnerability - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145717)

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-126533** CVSS 8.8 HIGH - A security issue was discovered in Kubernetes where an authenticated user who can create resources and control Services, Pods, or Nodes may be able to obtain the kube-controller-manager garbage collector's service accou… - **watching: kubernetes** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-126533)
- **CVE-2026-124275** CVSS 8.0 HIGH - A security issue was discovered in Kubernetes where an authenticated user who can create or update a CustomResourceDefinition, and read its custom resources, may be able to execute arbitrary code as the kube-apiserver p… - **watching: kubernetes** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-124275)
- **CVE-2026-143941** CVSS 7.5 HIGH - A use-after-free in Node.js HTTP/2 file responses lets a remote, unauthenticated client crash a server that uses stream.respondWithFD\(\). FileHandle::ReadStart\(\) hands the in-flight read to the libuv thread pool, but the… - **watching: node.js** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-143941)
- **CVE-2026-143948** CVSS 7.5 HIGH - A denial of service in Node.js crypto lets a remote attacker block the event loop by supplying a PEM public key that carries Proc-Type: 4,ENCRYPTED and DEK-Info headers. When parsing PUBLIC KEY, RSA PUBLIC KEY and CERTI… - **watching: node.js** - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-143948)
- **CVE-2026-130526** CVSS 10.0 CRITICAL - ColdFusion is affected by an Improper Restriction of XML External Entity Reference \('XXE'\) vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this v… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-130526)
- **CVE-2026-141501** CVSS 9.9 CRITICAL - Adobe Experience Manager is affected by an Improper Control of Generation of Code \('Code Injection'\) vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attac… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141501)
- **CVE-2026-144060** CVSS 9.9 CRITICAL - Unrestricted Upload of File with Dangerous Type vulnerability in Pdfcrowd Dev Team Save as PDF save-as-pdf-by-pdfcrowd allows Using Malicious Files.This issue affects Save as PDF: from n/a before 5.0.1. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144060)
- **CVE-2026-48739** CVSS 9.9 CRITICAL - Coolify is an open-source and self-hostable tool for managing servers, applications, and databases. From 4.0.0 until 4.1.1, addServer\(\) and promote\(\) in app/Livewire/Project/Shared/Destination.php accept client-controll… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-48739)
- **CVE-2026-48742** CVSS 9.9 CRITICAL - Coolify is an open-source and self-hostable tool for managing servers, applications, and databases. From 4.0.0 until 4.1.1, app/Livewire/Project/Service/Index.php, app/Livewire/Project/Service/DatabaseBackups.php, and a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-48742)
- **CVE-2026-59737** CVSS 9.9 CRITICAL - Coolify is an open-source and self-hostable tool for managing servers, applications, and databases. From 4.0.0-beta.436 until 4.2.0, Docker Compose resource creation is available to ordinary team members while validateD… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-59737)
- **CVE-2026-79765** CVSS 9.9 CRITICAL - Termix is a web-based server management platform with SSH, RDP, and VNC connectivity. From 1.7.0 until 2.5.1, ssh/tunnel/connect matched attacker-controlled endpointHost text against every user's hosts through host-inte… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-79765)
- **CVE-2026-140900** CVSS 9.8 CRITICAL - A security vulnerability in HCL Commerce 8.0.0.0 through 8.0.4.30 could allow denial of service, disclosure of user personal data, and performing of unauthorized administrative operations. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-140900)
- **CVE-2026-144061** CVSS 9.8 CRITICAL - Incorrect Privilege Assignment vulnerability in Paul Ryan Authorizer authorizer allows Privilege Escalation.This issue affects Authorizer: from n/a through 3.17.3. - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-144061)
- **CVE-2026-146629** CVSS 9.8 CRITICAL - The Nav Menu Manager plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 3.2.7.1 This is due to the \`Noakes\_Menu\_Manager::shortcode\(\)\` handler forwarding all shortcode attrib… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146629)
- **CVE-2026-86329** CVSS 9.8 CRITICAL - A flaw was found in the account\_api.create\_account endpoint of NooBaa, the Multi-Cloud Object Gateway used in OpenShift Data Foundation. The management API fails to require authentication or verify existing administrati… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-86329)
- **CVE-2026-132874** CVSS 9.6 CRITICAL - Adobe Experience Manager Forms JEE is affected by a Server-Side Request Forgery \(SSRF\) vulnerability that could result in privilege escalation. A low-privileged attacker could exploit this vulnerability to gain unauthor… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-132874)
- **CVE-2026-141165** CVSS 9.6 CRITICAL - Dreamweaver Desktop is affected by an OS Command Injection vulnerability that could result in arbitrary code execution. An attacker could exploit this vulnerability over the network. Exploitation of this issue requires… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141165)
- **CVE-2026-141685** CVSS 9.6 CRITICAL - Use after free in Input in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. \(Chromium security severity… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141685)
- **CVE-2026-141691** CVSS 9.6 CRITICAL - Use after free in ANGLE in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. \(Chromium security severity: Critical\) - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141691)
- **CVE-2026-141692** CVSS 9.6 CRITICAL - Out of bounds write in ANGLE in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. \(Chromium security severity: Critical\) - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141692)
- **CVE-2026-141700** CVSS 9.6 CRITICAL - Use after free in Linux Toolkit Theming in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. \(Chromium s… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141700)
- **CVE-2026-141701** CVSS 9.6 CRITICAL - Use after free in Chromoting in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via crafted network traffic. \(Chromium security severity: High\) - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141701)
- **CVE-2026-141702** CVSS 9.6 CRITICAL - Use after free in PageInfo in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted Chrome extension. \(Chro… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141702)
- **CVE-2026-141707** CVSS 9.6 CRITICAL - Use after free in Blink AI in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. \(Chromium security severity: High\) - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141707)
- **CVE-2026-141710** CVSS 9.6 CRITICAL - Use after free in SurfaceCapture in Google Chrome on on Windows prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. \(Chr… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141710)
- ...and 144 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-2grc-qr7q-6m36** CRITICAL - Gogs: Arbitrary file write via git diff --output argument injection in DiffBinary (go:gogs.io/gogs \(fixed 0.14.4\)) - [source](https://github.com/advisories/GHSA-2grc-qr7q-6m36)
- **GHSA-qmhq-mh7j-xr7c** CRITICAL - MongoDB Node.js driver SRV validation can redirect database traffic outside the expected domain (npm:mongodb \(fixed 7.8.0\)) - [source](https://github.com/advisories/GHSA-qmhq-mh7j-xr7c)
- **GHSA-2cjj-h43h-m6xj** HIGH - dcap-qvl: Unauthenticated CRL handling in the JavaScript verifier allows DCAP certificate-revocation bypass (npm:@​phala/dcap-qvl \(fixed 0.5.3\)) - [source](https://github.com/advisories/GHSA-2cjj-h43h-m6xj)
- **GHSA-68x5-h4fj-7x4j** HIGH - Syliud PayPal Plugin: Access token leak and SSRF via unauthenticated PayPal refund webhook (composer:sylius/paypal-plugin \(fixed 1.7.9\), composer:sylius/paypal-plugin \(fixed 2.0.11\)) - [source](https://github.com/advisories/GHSA-68x5-h4fj-7x4j)
- **GHSA-77w5-j825-v4qm** HIGH - MongoDB Node.js driver timeout can expose other users’ database replies (npm:mongodb \(fixed 6.22.0\), npm:mongodb \(fixed 7.8.0\)) - [source](https://github.com/advisories/GHSA-77w5-j825-v4qm)
- **GHSA-783c-g97w-mq7q** HIGH - d9 webhook flow error responses can expose sensitive data (npm:@​wbce-d9/api \(fixed 12.5.11\)) - [source](https://github.com/advisories/GHSA-783c-g97w-mq7q)
- **GHSA-79vf-xh44-8cpm** HIGH - django CMS allows staff users to disclose restricted plugin content via an unscoped parent lookup (pip:django-cms \(fixed 5.0.12\), pip:django-cms \(fixed 5.1.3\)) - [source](https://github.com/advisories/GHSA-79vf-xh44-8cpm)
- **GHSA-f5mx-f697-fcp9** HIGH - ESPHome: XSS via malformed SSID in the captive portal (pip:esphome \(fixed 2026.7.3\)) - [source](https://github.com/advisories/GHSA-f5mx-f697-fcp9)
- **GHSA-h8wf-g76c-wjwg** HIGH - frontmcp install writes outside \~/.frontmcp via manifest name path traversal (npm:frontmcp \(fixed 1.5.7\)) - [source](https://github.com/advisories/GHSA-h8wf-g76c-wjwg)
- **GHSA-mgh6-c957-m897** HIGH - Terragrunt: CAS Git source \`ref\` values can execute local commands through \`git fetch\` (go:github.com/gruntwork-io/terragrunt \(fixed 1.1.1\)) - [source](https://github.com/advisories/GHSA-mgh6-c957-m897)
- **GHSA-vwcw-r26r-22cc** HIGH - Delegated django CMS administrators can take over superuser accounts (pip:django-cms \(fixed 5.0.10\), pip:django-cms \(fixed 5.1.1\)) - [source](https://github.com/advisories/GHSA-vwcw-r26r-22cc)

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
| node | 27 | 27.0.0-alpha.0.2.0 | - | - |
| php | 8.2 | 8.2.36 | 8.2.35 | - |
| php | 8.3 | 8.3.37 | 8.3.36 | - |
| php | 8.4 | 8.4.28 | 8.4.27 | - |
| php | 8.5 | 8.5.13 | 8.5.12 | - |

## Sources

| Source | Status | Items | Note |
|---|---|---|---|
| CISA Known Exploited Vulnerabilities | OK | 4 | catalog 2026.12.09 |
| NVD \(new CVEs\) | OK | 169 | 1328 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 63 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 11 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 889 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
