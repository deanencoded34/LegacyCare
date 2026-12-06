# Deployment Architecture

**Status:** Candidate only; not deployed, runtime-tested or approved as a
supported complete combination.

## Candidate request path

The roadmap requires Nginx, Adobe ColdFusion and PostgreSQL. The following
design is a candidate based on Adobe's native Linux installation path and
Nginx's generic HTTP reverse-proxy capability. It does not claim Adobe
certification for Nginx or a verified database/JDK pairing.

```mermaid
flowchart LR
    U[Staff browser] -->|HTTPS| N[Nginx reverse proxy]
    N -->|Private HTTP upstream, exact listener TBD| CF[Adobe ColdFusion standalone server]
    CF -->|JDBC, driver/version TBD| DB[(PostgreSQL, version TBD)]
    CF --> LOG[Application logs]
    CF --> JOB[ColdFusion scheduled tasks]
```

## Component and boundary decisions

- **ColdFusion:** Candidate Adobe ColdFusion 2025 Update 14, native server
  configuration on 64-bit Ubuntu 24 LTS. Adobe documents a built-in Tomcat
  server configuration and a UNIX/Linux installation path.
- **Java:** Use only the JDK version confirmed by Adobe's current support matrix
  or installer. The local Java 25 runtime is not selected.
- **Nginx:** Intended as an HTTP reverse proxy, not as an assumed Adobe web
  server connector. The upstream address/port, forwarded headers, TLS, timeout,
  path handling, and session behavior must be validated against a running
  ColdFusion installation. No Nginx configuration is enabled yet.
- **PostgreSQL:** Use JDBC with parameterized application queries. Exact
  PostgreSQL server and pgJDBC versions await Adobe matrix confirmation and an
  actual datasource connection test.
- **Docker:** Not selected. No image or container support is asserted.
- **Secrets and networks:** Future datasource credentials must be external to
  Git. The database and ColdFusion management interfaces must not be exposed
  publicly. These boundaries require implementation and verification after
  infrastructure is available.

## Verification state

| Check | Result |
|---|---|
| Adobe documents Ubuntu 24 LTS | VERIFIED in system requirements; does not verify this container as the eventual host |
| Adobe ColdFusion installed and versioned | BLOCKED; runtime absent |
| Supported Java pairing | BLOCKED; exact current matrix detail not established |
| PostgreSQL/JDBC compatibility | BLOCKED; version combination and datasource absent |
| Nginx-to-ColdFusion reverse proxy | BLOCKED; both services absent; no config written or tested |
| ColdFusion-to-PostgreSQL connectivity | BLOCKED; services and datasource absent |
| Docker support and license suitability | NOT SELECTED; evidence is insufficient to claim an Adobe-supported image |

See [`ENVIRONMENT_BASELINE.md`](ENVIRONMENT_BASELINE.md) for cited vendor
evidence and the exact unblock requirements.
