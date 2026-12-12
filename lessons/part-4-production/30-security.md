# Lesson 30: Security

> ← [Lesson 29, Observability](29-observability.md) · [Course index](../README.md) · [Part 4: Running It in Production](./README.md) · [Lesson 31, Multi-region and disaster recovery](31-multi-region-and-dr.md) →

## Why it matters

Security is a non-functional requirement interviewers increasingly expect you to raise yourself, especially for payments, healthcare, multi-tenant SaaS and anything with personal data.

## What to cover

**Authentication (who are you):**
- Users: OAuth 2.0 / OpenID Connect through an identity provider. Short-lived access tokens (JWT) plus refresh tokens.
- Services: mTLS or signed service tokens (client credentials flow).

**Authorisation (what may you do):**
- Check permissions **per resource**, not just "is logged in". Broken object-level authorisation (changing an ID in the URL to read someone else's data) is the most common API vulnerability.
- RBAC (roles) for coarse access, ABAC or relationship-based access for fine-grained rules ("owner or shared with").

**JWT trade-off:** validating locally is fast and removes a dependency on the auth service, but revocation is hard before expiry. Use short expiry (5 to 15 minutes), refresh tokens and, if needed, a small revocation list.

**Data protection:**
- TLS in transit everywhere (mTLS internally for zero trust).
- Encryption at rest (KMS-managed keys); field-level encryption for especially sensitive fields.
- Secrets in a secrets manager (Vault, AWS Secrets Manager), never in code or images.
- Minimise and expire personal data. Know your compliance scope (GDPR, PCI DSS: never store raw card numbers; tokenise through the payment provider).

**Edge protection:** WAF, DDoS protection at the CDN, rate limiting, input validation and size limits, parameterised queries.

**Multi-tenancy:** every query scoped by tenant, enforced centrally (Postgres row-level security or a mandatory filter), with tests that try cross-tenant access.

**Auditability:** immutable audit logs for sensitive actions (who changed what, when).

## In Spring Boot

A resource server validating JWTs locally, with method-level authorisation:

```java
@Configuration
@EnableMethodSecurity
class SecurityConfig {
    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/health/**").permitAll()
                        .anyRequest().authenticated())
                .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()))  // validates signature via the issuer's JWKS
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .build();
    }
}

@Service
class DocumentService {
    @PreAuthorize("@documentAccess.canRead(#id, authentication.name)")   // object-level check, not just "logged in"
    public Document get(UUID id) { ... }
}
```

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com/realms/main
```

## Going deeper

### Threat modelling in five minutes

In an interview (and a design review), walk the data flow and ask **STRIDE** questions at each boundary:

| Threat | Question | Typical control |
|---|---|---|
| **S**poofing | Can someone pretend to be a user or service? | OIDC, mTLS, signed tokens |
| **T**ampering | Can data be modified in transit or at rest? | TLS, signatures (webhooks), integrity checks |
| **R**epudiation | Can someone deny an action? | Audit logs, immutable records |
| **I**nformation disclosure | Can data leak? | Authorisation, encryption, minimisation, masking |
| **D**enial of service | Can someone exhaust resources? | Rate limits, WAF, quotas, autoscaling with caps |
| **E**levation of privilege | Can someone gain more access? | Least privilege, object-level checks, input validation |

Name the two or three most relevant threats for the system at hand; that's what interviewers look for.

### Authentication flows

```mermaid
sequenceDiagram
    participant U as User / browser
    participant A as App (BFF)
    participant IdP as Identity provider
    participant API as API / resource server
    U->>A: Log in
    A->>IdP: Redirect: authorization code + PKCE
    IdP-->>U: Login page, MFA
    U->>IdP: Credentials
    IdP-->>A: Authorization code
    A->>IdP: Exchange code (+ PKCE verifier)
    IdP-->>A: Access token (short-lived JWT), refresh token, ID token
    A->>API: Bearer access token
    API->>API: Validate signature (cached JWKS), issuer, audience, expiry, scopes
```

- **Users:** OAuth 2.0 authorization code flow with **PKCE** (for SPAs and mobile apps), via an OIDC identity provider. MFA for sensitive accounts.
- **Services:** client credentials flow or mTLS-based workload identity (e.g. SPIFFE).
- **Browser apps:** prefer a BFF that keeps tokens server-side and uses secure, `HttpOnly`, `SameSite` cookies, rather than tokens in `localStorage` (exposed to XSS).

### Tokens: JWT trade-offs

| | Self-contained JWT | Opaque token (introspection) |
|---|---|---|
| Validation | Locally, by signature | Call the auth server (or cache) |
| Latency / dependency | None per request | Per request (cacheable) |
| Revocation | Hard until expiry | Immediate |
| Size | Larger | Small |

Common approach: short-lived JWT access tokens (5 to 15 minutes), longer-lived refresh tokens that can be revoked, and a small deny-list for emergencies (compromised account). Always validate `iss`, `aud`, `exp` and the signature algorithm (never accept `none`).

### Authorisation models

- **RBAC:** roles map to permissions (admin, editor, viewer). Simple; coarse.
- **ABAC:** policies over attributes (user department, resource region, time). Flexible; harder to audit.
- **ReBAC (relationship-based):** permissions from relationships ("can view if owner, or member of a group the document is shared with"), as in Google Zanzibar-style systems (OpenFGA, SpiceDB). Good for sharing models.
- **Policy engines** (OPA, Cedar) externalise rules so they're consistent and testable.

The non-negotiable: **object-level checks on every request**. BOLA/IDOR (changing an ID to access someone else's object) is the most common API vulnerability.

### Data protection

- **In transit:** TLS everywhere; mTLS internally.
- **At rest:** storage encryption with KMS-managed keys; **envelope encryption** (a data key per object or tenant, wrapped by a KMS master key) enables per-tenant key rotation and crypto-shredding (delete the key, the data becomes unreadable).
- **Field-level encryption or tokenisation** for the most sensitive fields (national IDs, card data via the PSP).
- **Minimise:** don't collect what you don't need; set retention and delete on schedule.
- **Right to erasure (GDPR):** know every place personal data lands: databases, caches, search indexes, logs, analytics, backups.

### Secrets

- Stored in a secrets manager (Vault, AWS Secrets Manager), injected at runtime, rotated automatically.
- Short-lived, dynamically issued credentials where possible (database credentials from Vault, IAM roles for workloads).
- Never in source code, container images, logs or client apps; scan repositories for leaks.

### Common web and API vulnerabilities

| Vulnerability | Defence |
|---|---|
| Injection (SQL, command) | Parameterised queries, ORM, input validation |
| BOLA / IDOR | Object-level authorisation everywhere |
| Broken authentication | Proven IdP, MFA, rate-limited login, secure session handling |
| XSS | Output encoding, Content Security Policy, `HttpOnly` cookies |
| CSRF | `SameSite` cookies, CSRF tokens for cookie-authenticated endpoints |
| SSRF | Allow-list outbound destinations; block metadata endpoints |
| Mass assignment | Explicit DTOs; never bind requests directly to entities |
| Excessive data exposure | Response DTOs with only needed fields |
| Unrestricted resource consumption | Size limits, pagination caps, rate limits, timeouts |

### Multi-tenancy isolation

| Model | Isolation | Cost |
|---|---|---|
| Shared tables with `tenant_id` | Logical (enforced by code or row-level security) | Lowest |
| Schema per tenant | Stronger; per-tenant migrations | Medium |
| Database per tenant | Strong; noisy-neighbour isolation | Highest |
| Cell or deployment per tenant | Strongest | Highest |

Enforce tenant scoping centrally: Postgres row-level security, a mandatory repository filter, or tenant-aware data sources, plus automated tests that attempt cross-tenant access.

### Auditing and detection

- Immutable audit logs for sensitive actions (who, what, when, from where).
- Alert on anomalies: impossible travel, mass downloads, privilege changes.
- Supply-chain security: dependency scanning, signed artefacts, minimal base images.

## In Spring Boot: tenant isolation and safe binding

```java
// Row-level security in Postgres, with the tenant set per transaction
@Component
class TenantConnectionCustomizer {
    @Transactional
    public <T> T inTenant(String tenantId, Supplier<T> work) {
        jdbc.queryForObject("select set_config('app.tenant_id', ?, true)", String.class, tenantId);
        return work.get();
    }
}
```

```sql
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON documents
    USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

(The application must connect as a role that doesn't own the table and lacks `BYPASSRLS`, or the policy won't apply.)

```java
// Never bind request bodies directly to entities (mass assignment)
record UpdateProfileRequest(@Size(max = 100) String displayName, @Email String email) {}

@PatchMapping("/api/v1/users/me")
ProfileDto update(@Valid @RequestBody UpdateProfileRequest req, @AuthenticationPrincipal Jwt jwt) {
    return profiles.update(jwt.getSubject(), req);    // role, tenant, verified flags can't be set by the client
}
```

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Missing object-level check | Users read others' data | Check ownership in every handler; tests |
| Long-lived tokens, no revocation | Stolen token usable for days | Short expiry, refresh rotation, deny-list |
| Tokens in localStorage | Stolen via XSS | BFF with HttpOnly cookies |
| Secrets in Git or images | Credential compromise | Secrets manager, scanning, rotation |
| Tenant filter forgotten | Cross-tenant leak | RLS or central enforcement |
| Personal data in logs | Compliance breach | Masking, log review, retention |

## At scale: what changes

- Centralised policy (OPA, Zanzibar-style services) shared across services.
- Workload identity and zero-trust networking via a mesh.
- Dedicated security reviews, threat models per feature, bug bounties, and continuous compliance evidence.

## The follow-up ladder

1. **"How do users authenticate?"** → OIDC with authorization code + PKCE; short-lived JWT access tokens validated locally.
2. **"How do you revoke a stolen token?"** → Access tokens expire in minutes; refresh tokens are revocable; a small deny-list handles emergencies.
3. **"How do you stop user A reading user B's document?"** → Object-level authorisation in the service on every request, plus 404 for objects they can't see.
4. **"And tenants?"** → Tenant ID from the token, enforced centrally by Postgres row-level security, with tests that try cross-tenant access.

---

## Defend it

> "Users authenticate through an OIDC provider and get short-lived JWTs, which the gateway and services validate locally against the issuer's keys, so there's no auth call per request. Every endpoint checks object-level permissions. Internal traffic uses mTLS, secrets live in a secrets manager, data is encrypted at rest with KMS, and card data never touches us: the payment provider tokenises it."

## Common mistakes

- Checking authentication but not object-level authorisation.
- Long-lived JWTs with no revocation strategy.
- Secrets in config files or environment variables committed to Git.
- Tenant isolation that relies on every developer remembering a `WHERE tenant_id = ?`.

---

## Check yourself

<details>
<summary>1. Why is PKCE used with the authorization code flow in SPAs and mobile apps?</summary>

These clients can't keep a client secret. PKCE binds the authorization code to a one-time verifier the client generated, so an intercepted code can't be exchanged for tokens by someone else.
</details>

<details>
<summary>2. What is BOLA/IDOR and how do you prevent it?</summary>

Broken object-level authorisation: an attacker changes an object ID in a request to access data they don't own. Prevent it by checking that the authenticated principal may access that specific object on every request.
</details>

<details>
<summary>3. What is envelope encryption and why is it useful?</summary>

Data is encrypted with a data key, which is itself encrypted by a master key in a KMS. It enables per-tenant or per-object keys, cheap key rotation, and crypto-shredding by deleting a data key.
</details>

<details>
<summary>4. Why do Postgres row-level security policies sometimes "not work"?</summary>

Table owners and roles with `BYPASSRLS` bypass policies by default. The application must connect as a non-owner role without bypass, and set the tenant context per transaction.
</details>

---

## Recap

- Threat-model with STRIDE at trust boundaries; name the top threats.
- OIDC with PKCE for users, workload identity for services; short-lived JWTs with revocable refresh tokens.
- Object-level authorisation on every request; RBAC, ABAC or ReBAC with central policy.
- Encrypt in transit and at rest (envelope encryption), minimise and expire personal data, manage secrets centrally.
- Enforce tenant isolation centrally and test it.

---

**Next: [Lesson 31, Multi-region and disaster recovery](31-multi-region-and-dr.md)**
