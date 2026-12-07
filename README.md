# Security report 2026-12-07

Generated 2026-12-07 17:03 UTC by an automated job. Window: last 24 hours. Not a substitute for the official vendor advisories.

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

No new entries in the window.

## Critical new CVEs and CVEs about watched products (NVD)

- **CVE-2026-125690** CVSS 10.0 CRITICAL - A chain of vulnerabilities in TeamViewer Remote, Tensor and ONE clients could allow an unauthenticated attacker to achieve remote code execution \(RCE\). Fixed versions are available for all affected products and platform… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-125690)
- **CVE-2026-133538** CVSS 9.8 CRITICAL - Mogh Tech's Komodo, versions 1.13.0 through 2.3.4, ships with a published default value for the secret used to sign login tokens \(CWE-1392\). If a deployment keeps that default, an unauthenticated attacker who knows the… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-133538)
- **CVE-2026-133539** CVSS 9.8 CRITICAL - Mogh Tech’s Komodo Periphery v1.19.5 does not require authentication on its HTTP JSON-RPC endpoint when no passkeys are configured, which is the shipped default \(CWE-306\). An unauthenticated remote attacker can run arbi… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-133539)
- **CVE-2026-142118** CVSS 9.8 CRITICAL - ONLYOFFICE Workspace versions 12.8.0 and earlier use a shared default key to sign authentication tokens. An unauthenticated remote attacker who knows this key can forge authentication tokens and obtain administrator-lev… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-142118)
- **CVE-2026-142119** CVSS 9.8 CRITICAL - ONLYOFFICE Workspace versions 12.8 and earlier running on Mono do not validate the integrity of ViewState data on the affected authentication page. An unauthenticated remote attacker can exploit this weakness to execute… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-142119)
- **CVE-2026-143522** CVSS 9.8 CRITICAL - In the Linux kernel, the following vulnerability has been resolved: net: prevent receive header offset overflow during decapsulation Repeated decapsulation can leave skb-&gt;data far from skb-&gt;head while the remaining pack… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-143522)
- **CVE-2026-143754** CVSS 9.8 CRITICAL - In the Linux kernel, the following vulnerability has been resolved: net: bcm4908\_enet: order the TX ring index accesses Since the TX interrupt was added, poll\_tx\(\) runs in its own NAPI and does not take the TX queue loc… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-143754)
- **CVE-2026-143551** CVSS 9.4 CRITICAL - In the Linux kernel, the following vulnerability has been resolved: RDMA/srpt: widen the indirect RDMA context counters srpt\_send\_ioctx::n\_rdma and ::n\_rw\_ctx are u8, and neither of the values stored in them is bounded… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-143551)
- **CVE-2026-103639** CVSS 9.3 CRITICAL - Improper input validation vulnerability in Genians Genian ZTNA V6.0 allows Authentication Bypass and Privilege Escalation. This issue affects Genian ZTNA V6.0: from Genian ZTNA 6.0.26 LTS Release\(Revision 129270\) before… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-103639)
- **CVE-2026-141995** CVSS 9.3 CRITICAL - This vulnerability exists in the eSSL eTimeTrackLite due to insufficient validation and sanitization of user supplied input in the parameter of an API endpoint. An unauthenticated remote attacker could exploit this vuln… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-141995)
- **CVE-2026-145767** CVSS 9.3 CRITICAL - A vulnerability has been found in Edimax BR-6288ACL 1.12. Impacted is the function formAccept of the file /goform/formAccept. Such manipulation of the argument submit-url leads to command injection. The attack may be pe… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145767)
- **CVE-2026-145768** CVSS 9.3 CRITICAL - A vulnerability was found in Edimax BR-6288ACL 1.12. The affected element is an unknown function of the file /goform/formAutoFWupgrade. Performing a manipulation of the argument tftpsIP results in os command injection.… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145768)
- **CVE-2026-145769** CVSS 9.3 CRITICAL - A vulnerability was determined in Edimax BR-6288ACL up to 1.12. The impacted element is an unknown function of the file /goform/formWlanMP. Executing a manipulation of the argument e2pTxFreqOffset can lead to os command… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145769)
- **CVE-2026-145770** CVSS 9.3 CRITICAL - A vulnerability was identified in Edimax BR-6288ACL 1.12. This affects the function formWlbasic of the file /goform/formWlbasic of the component POST Request Handler. The manipulation of the argument repeaterSSID leads… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145770)
- **CVE-2026-145771** CVSS 9.3 CRITICAL - A security flaw has been discovered in Edimax BR-6288ACL up to 1.12. This impacts the function wlgetHiddenSSIDinfo5g of the file /goform/formWlbasic5G. The manipulation of the argument repeaterSSID results in os command… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145771)
- **CVE-2026-145810** CVSS 9.3 CRITICAL - NebulaGraph through 3.8.0 contains a missing authentication vulnerability in the metad Thrift MetaService that allows unauthenticated attackers to invoke user and role management RPCs. Attackers with network access to t… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145810)
- **CVE-2026-145825** CVSS 9.3 CRITICAL - Memphis through 1.4.4 contains a hardcoded default root password vulnerability that allows unauthenticated attackers to gain administrative access when ROOT\_PASSWORD is unset. Attackers can log in as root via POST /api/… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145825)
- **CVE-2026-145858** CVSS 9.3 CRITICAL - A flaw has been found in Edimax BR-6288ACL 1.12. Affected by this issue is the function mp of the file /goform/mp. Executing a manipulation of the argument command can lead to os command injection. It is possible to lau… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145858)
- **CVE-2026-145892** CVSS 9.3 CRITICAL - A security vulnerability has been detected in D-Link DCS-6501LH 3.03.02. This affects the function ValidateAuthorizationHeader of the component RTSP Server. Such manipulation of the argument Username leads to stack-base… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145892)
- **CVE-2026-145893** CVSS 9.3 CRITICAL - A vulnerability was detected in D-Link DCS-6501LH 3.03.02. This vulnerability affects the function ExecuteOneAccept of the file aoni\_ipc of the component mydlink StreamProxy. Performing a manipulation of the argument Co… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145893)
- **CVE-2026-145894** CVSS 9.3 CRITICAL - A flaw has been found in D-Link DCS-6501LH 3.03.02. This issue affects the function GetContentlen of the file aoni\_ipc of the component mydlink StreamProxy. Executing a manipulation can lead to stack-based buffer overfl… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145894)
- **CVE-2026-146463** CVSS 9.3 CRITICAL - The Electronic Bulletin Board System developed by Excellent Infotek has an Arbitrary File Upload vulnerability. Unauthenticated remote attackers can upload and execute web shell backdoors, thereby enabling arbitrary cod… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146463)
- **CVE-2026-145814** CVSS 9.2 CRITICAL - MeterSphere 3.6.4-lts through 3.6.10-lts contains an authentication bypass vulnerability in ApiKeyHandler.getUser that allows unauthenticated attackers to log in using only a valid accessKey. Attackers can send a signat… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-145814)
- **CVE-2026-146430** CVSS 9.2 CRITICAL - The CapturePrivate resource in website/web/genericapi.py handles POST requests to make a capture private and return an access seed. Prior to this patch, the handler unconditionally called lookyloo.change\_visibility\(capt… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146430)
- **CVE-2026-146610** CVSS 9.2 CRITICAL - DooTask 0.25.39 through 1.11.0 contains a session token forgery vulnerability that allows attackers to impersonate users because Doo::tokenEncode uses a hard-coded 3DES-ECB key without nonce or MAC. Attackers who know a… - [source](https://nvd.nist.gov/vuln/detail/CVE-2026-146610)
- ...and 3 more (see the source).

## GitHub reviewed advisories (critical, plus high in watched ecosystems)

- **GHSA-343g-5v7x-x325** HIGH - node-tar: Uncapped linkpath drives quadratic getDirs in async path reservation causing uncatchable OOM DoS (npm:tar \(fixed 8.0.0\)) - [source](https://github.com/advisories/GHSA-343g-5v7x-x325)
- **GHSA-5qxq-cgm8-6j7r** HIGH - node-tar async extract: deep symlink linkpath reaches quadratic getDirs, causing uncatchable heap-exhaustion DoS (npm:tar \(fixed 8.0.0\)) - [source](https://github.com/advisories/GHSA-5qxq-cgm8-6j7r)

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
| CISA Known Exploited Vulnerabilities | OK | 0 | catalog 2026.12.04 |
| NVD \(new CVEs\) | OK | 28 | 673 CVEs published in window; showing CRITICAL \(9.0+\) and CVEs about a watched product itself; 13 more only mention one \(apps, plugins, libraries\) and are not… |
| GitHub Advisory Database | OK | 2 | critical in all ecosystems; high only for composer, go, npm, pip |
| nodejs.org release index | OK | 0 | 886 versions in index |
| go.dev downloads | OK | 0 | branches: 1.26, 1.27 |
| php.net releases | OK | 0 | branches: 8.2, 8.3, 8.4, 8.5 |

## How to use this

- Run [`patchcheck`](https://github.com/rahuldeeptech-spe/rd) on your servers to see whether they are affected.
- Subscribe: Watch the repository (Custom > Issues) for alerts, or follow the branch feed `/commits/reports.atom`.
- Entries marked REVIEW mean the rules in `advisories.tsv` may be stale. A maintainer must confirm them against the official advisory.


Past reports: [archive/](archive/)
