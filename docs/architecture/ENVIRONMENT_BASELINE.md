# Environment and Compatibility Baseline

**Assessment date:** 2026-12-06  
**Status:** BLOCKED — documentary candidate only; no supported end-to-end stack
or runtime has been verified.

## Candidate platform evidence

| Component | Candidate / observed version | Authoritative evidence | Result |
|---|---|---|---|
| Adobe ColdFusion | 2025 release, Update 14 (build `2025,0,14,332029`) | [Adobe ColdFusion 2025 updates](https://guides.adobe.com/coldfusion/en/docs/introduction-to-coldfusion/coldfusion-2025-updates.html) lists Update 14, released 2026-10-13 | Current candidate by update status; not installed or licensed here |
| Linux | Ubuntu 24 LTS; local container is Ubuntu 24.04.5 x86_64 | [Adobe ColdFusion Enterprise system requirements](https://guides.adobe.com/coldfusion/en/docs/introduction-to-coldfusion/system-requirements_1.html) lists Ubuntu 24 LTS for 64-bit Linux | OS family is listed as supported; local container is not a verified deployment host |
| Java | Local Microsoft OpenJDK `25.0.5.0.2`; deployment JDK not selected | Adobe links a [ColdFusion 2025 Update 8 support matrix](https://helpx.adobe.com/pdf/cf2025-8-support-matrix.pdf), but its PDF content was not text-extractable in the available environment; current product docs do not state the exact JDK pairing in their HTML text | BLOCKED — do not assume local Java 25 is supported or choose an arbitrary JDK |
| PostgreSQL | No local server/client. PostgreSQL 18.7 is a possible evaluation candidate, not a selection | Adobe's [ColdFusion FAQ](https://guides.adobe.com/coldfusion/en/docs/introduction-to-coldfusion/faq.html) lists PostgreSQL generally and refers to the same support matrix for details. Upstream [versioning policy](https://www.postgresql.org/support/versioning/) lists currently supported majors/minors | BLOCKED — exact Adobe-supported PostgreSQL versions and target server version not confirmed |
| PostgreSQL JDBC | Current pgJDBC listed as `42.7.15` | Official [pgJDBC download page](https://jdbc.postgresql.org/download/) says the current JDBC 4.2 driver requires Java 8+ and supports PostgreSQL 8.4+ (with stated testing limitations) | Driver baseline found; ColdFusion/JDK/database-version pairing and datasource test are still required |
| Nginx | Not installed in the current container; version not selected | Nginx's [proxy module documentation](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) documents generic HTTP reverse proxying via `proxy_pass`. Adobe's [FAQ](https://guides.adobe.com/coldfusion/en/docs/introduction-to-coldfusion/faq.html) names IIS and Apache as supported web servers, not Nginx | Generic proxy architecture is feasible in principle; Adobe-specific support and runtime request path are unverified |
| Docker | CLI `29.9.2` only; no daemon status verified | Adobe product FAQ/release material mentions containerization, but the reviewed official sources do not establish an Adobe-maintained image, image provenance, support lifecycle, or license terms for a selected CF release | BLOCKED — Docker is not selected or claimed supported |
| Adobe licensing | No Adobe runtime/license is present in the container | Adobe's [2025 installation guide](https://guides.adobe.com/coldfusion/en/docs/install-and-configure-coldfusion/installing-the-server-configuration.html) describes Developer edition as free for local-host development with a two-remote-IP access limit, trial edition, and deployment license categories. The [licensing guide](https://guides.adobe.com/coldfusion/en/docs/install-and-configure-coldfusion/__references__/coldfusion-new-licensing-activation.html) documents 2025 NUL/FRL licensing | License terms must be accepted and the allowed development mode selected before installation; production use is out of scope |

The Adobe requirements page lists Ubuntu 24 LTS but the linked support matrix
is versioned for Update 8 while the updates page lists Update 14. Do not infer
that every support-matrix detail is unchanged across updates. Confirm the
current official matrix and the exact installed JDK before selecting the
runtime.

## Development-container observation

The inspected container is Ubuntu 24.04.5 LTS, x86_64, kernel
`6.8.0-1070-azure`, with Microsoft OpenJDK `25.0.5.0.2`, Git `2.56.0`, and
Docker CLI `29.9.2`. ColdFusion, PostgreSQL client/process, and Nginx were not
observed. These are inspection facts only; none establishes a supported
application deployment.

## Deployment decision status

- **Candidate for evaluation:** Adobe ColdFusion 2025 Update 14 on a 64-bit
  Ubuntu 24 LTS host using Adobe's native server installer and its
  documentation-supported runtime/JDK pairing.
- **Not selected:** A specific Java release, PostgreSQL major, pgJDBC artifact
  deployment, Nginx version, or Adobe Docker image.
- **Docker:** Do not use for this project until Adobe image provenance, support,
  licensing and configuration are verified. The local Docker CLI alone is not
  evidence of ColdFusion container support.
- **Runtime verification:** BLOCKED pending an authorized ColdFusion runtime
  and access to PostgreSQL and Nginx services. Version checks or generic docs
  are not substitutes for a request-path test.

## Required resolution before Stage 2 can pass

1. Verify the current Adobe support matrix for ColdFusion 2025 Update 14,
   including Java, operating system, database, JDBC driver and web-server
   combinations.
2. Obtain an authorized Developer edition or other permitted ColdFusion
   installation and accept its terms through the license holder.
3. Provide or provision the matched PostgreSQL and Nginx services.
4. Install the selected versions, configure the datasource and proxy, and
   capture actual ColdFusion version, Java version, database connectivity and
   Nginx-to-ColdFusion request-path evidence.
5. Only then publish a verified deployment setup and configuration.
