# Chapter 5: Authentication and Authorization

---

**Volume:** V — API & Service Design
**Reviewed On:** July 2026

---

## Internal Mechanism

### Authentication (Who are you?) vs. Authorization (What can you do?)

```
  Request → [Authentication] → "This is student 7891"
                                      │
                                      ▼
                              [Authorization] → "Student 7891 can read exam 1042 
                                                  but cannot modify it"
```

### Authentication Mechanisms

**API Keys:** Simple. For server-to-server. No user context.
```
Authorization: Bearer sk_live_abc123xyz
```

**JWT (JSON Web Token):** Self-contained token with claims. Stateless verification.
```
Header: {"alg": "RS256", "typ": "JWT"}
Payload: {"sub": "user_7891", "role": "student", "exp": 1690000000}
Signature: RS256(header + payload, private_key)

Verification: public key verifies signature. No DB lookup needed.
```

**OAuth 2.0 Flows:**
- **Authorization Code** (web apps): User redirected to auth server, code exchanged for token
- **Client Credentials** (service-to-service): Service authenticates directly, gets token
- **PKCE** (mobile/SPA): Authorization Code + code verifier for public clients

### Authorization Models

**RBAC (Role-Based Access Control):**
```
Roles: admin, professor, student
Permissions: admin → [create_exam, grade_exam, view_all]
             professor → [create_exam, grade_exam]
             student → [take_exam, view_own_grades]
```

**ABAC (Attribute-Based Access Control):**
```
Rule: allow IF user.department == resource.department 
         AND user.role == "professor"
         AND time.now < resource.deadline
```

### JWT Best Practices

- **Short-lived access tokens** (15 min) + **long-lived refresh tokens** (7 days)
- Store refresh tokens server-side (revocable). Access tokens are stateless.
- Use RS256 (asymmetric) not HS256 (symmetric) for multi-service verification
- Include minimal claims. Sensitive data stays in the database, not the token.
- **Never store JWTs in localStorage** (XSS vulnerable). Use httpOnly cookies or in-memory.

### Single Sign-On (SSO)

SSO lets users authenticate once and access multiple applications without re-logging:

```
  User → App A → "Not logged in" → Redirect to Identity Provider (IdP)
  User → IdP → Login with credentials → IdP issues token
  User → App A → Token verified → Logged in ✓
  User → App B → Token verified (same IdP) → Logged in ✓ (no re-login!)
```

**Protocols:**
- **SAML** (enterprise): XML-based, older, widely used in corporate environments (Okta, Azure AD)
- **OIDC** (modern): JSON/JWT-based, built on OAuth 2.0. Simpler. Preferred for new systems.

**Components:** Identity Provider (IdP) authenticates users. Service Provider (SP) trusts the IdP.

**Production providers:** Okta, Auth0, Azure AD, Google Identity, Keycloak (self-hosted).

### TLS, mTLS, and Transport Security

**TLS (Transport Layer Security):** Encrypts data in transit. HTTPS = HTTP + TLS.

```
  Client → TLS handshake → Server presents certificate
  Client verifies certificate against trusted CA
  Symmetric encryption established → all data encrypted
```

**mTLS (Mutual TLS):** Both client AND server present certificates. Used for service-to-service in zero-trust architectures.

```
  Service A → presents its certificate → Service B
  Service B → presents its certificate → Service A
  Both verify each other → encrypted + authenticated channel
  
  Used by: Istio service mesh, internal microservice communication
```

**In practice:**
- TLS for everything external (HTTPS everywhere, no exceptions)
- mTLS for internal service-to-service (via service mesh like Istio/Linkerd)
- TLS termination at the load balancer or API gateway (Vol V, Ch 8)

---

## Revision Box

- **Authentication**: who are you (API keys, JWT, OAuth 2.0)
- **Authorization**: what can you do (RBAC, ABAC)
- JWT: stateless, self-contained, verify with public key. Short-lived (15 min).
- OAuth 2.0: Authorization Code (web), Client Credentials (service-to-service), PKCE (mobile)
- **SSO**: authenticate once, access multiple apps. OIDC (modern) or SAML (enterprise).
- **TLS**: encrypt in transit (HTTPS). **mTLS**: mutual auth for service-to-service.
- RBAC for simple role hierarchies; ABAC for complex attribute-based rules
- Never store sensitive data in JWT payload (base64 decoded, not encrypted)

**Next: [Rate Limiting →](ch06-rate-limiting.md)**
