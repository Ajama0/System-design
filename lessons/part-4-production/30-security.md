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

## Defend it

> "Users authenticate through an OIDC provider and get short-lived JWTs, which the gateway and services validate locally against the issuer's keys, so there's no auth call per request. Every endpoint checks object-level permissions. Internal traffic uses mTLS, secrets live in a secrets manager, data is encrypted at rest with KMS, and card data never touches us: the payment provider tokenises it."

## Common mistakes

- Checking authentication but not object-level authorisation.
- Long-lived JWTs with no revocation strategy.
- Secrets in config files or environment variables committed to Git.
- Tenant isolation that relies on every developer remembering a `WHERE tenant_id = ?`.

---

**Next: [Lesson 31, Multi-region and disaster recovery](31-multi-region-and-dr.md)**
