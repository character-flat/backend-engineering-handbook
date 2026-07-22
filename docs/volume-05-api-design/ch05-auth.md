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

---

## Revision Box

- **Authentication**: who are you (API keys, JWT, OAuth 2.0)
- **Authorization**: what can you do (RBAC, ABAC)
- JWT: stateless, self-contained, verify with public key. Short-lived (15 min).
- OAuth 2.0: Authorization Code (web), Client Credentials (service-to-service), PKCE (mobile)
- RBAC for simple role hierarchies; ABAC for complex attribute-based rules
- Never store sensitive data in JWT payload (base64 decoded, not encrypted)

**Next: [Rate Limiting →](ch06-rate-limiting.md)**
