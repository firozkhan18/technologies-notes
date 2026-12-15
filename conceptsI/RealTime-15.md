JWT in Spring Boot: Complete Interview Questions and Answers

Let's cover JWT (JSON Web Token) from beginner to advanced Spring Boot microservices interviews, including how Spring Security validates JWTs, practical Java code, security issues, debugging and real-world scenarios.

Part 1: How does Spring Boot validate a JWT?

This is one of the most important JWT interview questions.

Question: Your Spring Boot service receives a JWT. How does it validate it?

When a client sends a JWT to a Spring Boot service, Spring Security validates it using the configured JWT decoder.

The validation process generally involves:

1. Extracting the JWT from the Authorization header.
2. Checking the JWT structure.
3. Verifying the digital signature.
4. Checking the expiration (exp) claim.
5. Checking the not-before (nbf) claim, if present.
6. Validating the issuer (iss), if configured.
7. Validating the audience (aud), if configured.
8. Converting JWT claims into Spring Security authorities.
9. Creating an authenticated SecurityContext.
10. Applying authorization rules to the requested endpoint.

1. JWT architecture

Client

Authorization: Bearer JWT

Spring Security Filter Chain

BearerTokenAuthenticationFilter

JwtAuthenticationProvider

JwtDecoder

Signature + Claims validation

SecurityContext

Authenticated user and authorities

Authorization

Roles, permissions, endpoint access

Controller executes

2. JWT structure

A JWT consists of three parts:

text

HEADER.PAYLOAD.SIGNATURE

Example:

text

eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9
.
eyJzdWIiOiJqb2huIiwicm9sZXMiOlsiVVNFUiJdfQ
.
SIGNATURE

Part | Purpose
Header | Algorithm and token type
Payload | User information and claims
Signature | Verifies token integrity and authenticity

Example decoded header:

json

{
  "alg": "RS256",
  "typ": "JWT"
}

Example decoded payload:

json

{
  "sub": "john",
  "iss": "https://auth.example.com",
  "aud": ["product-service"],
  "roles": ["USER"],
  "iat": 1790000000,
  "exp": 1790003600
}

Important: JWT payload is Base64URL encoded, not encrypted. Anyone holding the token can generally decode its payload. Never store passwords or sensitive secrets inside it.

3. How does signature validation work?

Suppose Authentication Service creates a JWT using RSA.

Authentication Service

Private key

Signs the JWT

Product Service

Public key

Verifies the JWT signature

The process:

1. Authentication Service signs the token using its private key.
2. Client receives the JWT.
3. Client sends JWT to Product Service.
4. Product Service uses the trusted public key to verify the signature.
5. If the signature is invalid, authentication fails.

The public key cannot be used to create a valid RSA signature.

For HMAC algorithms such as HS256, the same shared secret is used for signing and verification.

Interview point: A valid signature alone does not mean the token is valid for your service. You must also validate relevant claims, such as issuer, audience and expiration.

Part 2: Complete Spring Boot JWT validation code

Let's implement JWT validation using Spring Boot 3 and Spring Security 6.

We'll use:

- Java 17+
- Spring Boot 3.x
- Spring Security
- OAuth2 Resource Server
- RSA public/private key infrastructure

4. Maven dependencies

xml


<dependencies>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

</dependencies>


5. application.yml

yaml

server:
  port: 8081

spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com

This tells Spring Security which trusted identity provider issued the JWT.

The identity provider must expose the expected OIDC discovery metadata and signing keys.

For a service using a directly configured public key, you can configure a JwtDecoder bean instead.

6. SecurityConfig.java

java

package com.demo.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        return http
            .csrf(csrf -> csrf.disable())

            .sessionManagement(session ->
                session.sessionCreationPolicy(
                    SessionCreationPolicy.STATELESS
                )
            )

            .authorizeHttpRequests(auth -> auth

                .requestMatchers("/public/**").permitAll()

                .requestMatchers("/admin/**")
                    .hasRole("ADMIN")

                .anyRequest().authenticated()
            )

            .oauth2ResourceServer(oauth ->
                oauth.jwt(jwt -> {})
            )

            .build();
    }
}

For this example, assume the service exclusively uses bearer tokens in the Authorization header. If you use cookies or browser-managed credentials, evaluate CSRF protection before disabling it.

7. ProductController.java

java

package com.demo.controller;

import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/products")
public class ProductController {

    @GetMapping
    public String getProducts(Authentication authentication) {

        return "Welcome " + authentication.getName()
            + ". Products fetched successfully.";
    }

    @GetMapping("/admin")
    public String getAdminProducts() {

        return "Admin products";
    }
}

8. How to test

Request:

http

GET http://localhost:8081/products
Authorization: Bearer YOUR_JWT

Expected result:

text

Welcome john. Products fetched successfully.

If the JWT is invalid or expired:

http

HTTP/1.1 401 Unauthorized

If the JWT is valid but the user lacks the required role:

http

HTTP/1.1 403 Forbidden

Part 3: JWT basic interview questions and answers

Q1. What is JWT?

JWT stands for JSON Web Token.

It is a compact, URL-safe token format used to securely transmit claims between parties.

Common uses:

- User authentication.
- Authorization.
- Stateless API security.
- Communication between microservices.

Q2. Is JWT stateful or stateless?

JWT-based authentication is generally stateless.

The server does not need to maintain an HTTP session for each authenticated user.

The client sends the token with each request, and the server validates it.

However, applications may maintain server-side state for refresh tokens, revocation, logout or other security controls.

Q3. Where should the client store JWT?

Depends on the application.

- Browser: Prefer secure, HttpOnly, Secure cookies with appropriate SameSite and CSRF protection.
- Mobile application: Use operating-system-backed secure storage.
- Backend-to-backend: Use secure credential storage and protected transport.

Avoid storing sensitive tokens in browser local storage when a safer architecture is available.

Q4. Is JWT encrypted?

Not necessarily.

A normal signed JWT (JWS) is not encrypted.

Anyone possessing it can decode its header and payload.

JWT can also use JWE for encryption, but signing and encryption are different operations.

Q5. What is the difference between JWT and OAuth2?

JWT | OAuth 2.0
Token format | Authorization framework
Contains claims | Defines authorization flows
Can be signed | Can use JWT or opaque tokens
Can be validated locally | Token validation depends on token type

OAuth2 does not require JWT. It can also use opaque access tokens.

Q6. What is the difference between JWT and session-based authentication?

Session | JWT
Server maintains session state | Can be stateless
Session ID stored by client | Token stored by client
Server looks up session | Server validates token
Easy centralized session invalidation | Revocation needs additional design
Session storage required | No session storage required for basic validation

Q7. What are JWT claims?

Claims are statements about the user or token.

There are three categories:

- Registered claims: Standard claims such as iss, sub, aud, exp.
- Public claims: Claims with names designed to avoid collisions.
- Private claims: Application-specific claims such as roles or department.

Q8. Explain important JWT claims.

Claim | Meaning
iss | Issuer
sub | Subject/user identity
aud | Intended audience
exp | Expiration time
iat | Issued-at time
nbf | Not valid before
jti | Unique token identifier

Q9. What happens if JWT expires?

Spring Security rejects an expired JWT during validation.

Typically, the API returns:

http

HTTP/1.1 401 Unauthorized

The client can use a valid refresh token to obtain a new access token, subject to the identity provider's refresh policy.

Q10. What is the difference between access token and refresh token?

Access token | Refresh token
Used to access APIs | Used to obtain new access tokens
Short-lived | Usually longer-lived
Sent to resource APIs | Sent only to authorization server
Validated by resource server | Validated by authorization server

Refresh tokens should be protected carefully, rotated where appropriate and revoked when necessary.

Part 4: JWT advanced technical questions

Q11. What is the difference between HS256 and RS256?

HS256 — Symmetric signing

One shared secret

Same secret signs and verifies the JWT.

RS256 — Asymmetric signing

Private key + Public key

Private key signs; public key verifies.

HS256 | RS256
Symmetric | Asymmetric
Shared secret | Key pair
Every verifier needs secret | Verifiers need public key
Key distribution is sensitive | Easier multi-service verification

For a distributed microservices architecture, RS256 is often convenient because many services can verify tokens without sharing the signing private key.

Q12. What is JWKS?

JWKS means JSON Web Key Set.

It is a JSON document containing public keys used to verify signed JWTs.

Example endpoint:

text

https://auth.example.com/.well-known/jwks.json

Product Service can retrieve public keys from this endpoint and use them to verify tokens.

Q13. What is kid in JWT?

kid means Key ID.

It identifies which signing key was used to sign a token.

Example JWT header:

json

{
  "alg": "RS256",
  "kid": "key-2026-01",
  "typ": "JWT"
}

When keys rotate, the identity provider can publish multiple public keys in JWKS.

The resource server selects the matching key using kid.

Q14. What is JWT key rotation?

Key rotation means periodically replacing cryptographic signing keys.

Typical process:

1. Generate a new signing key pair.
2. Publish its public key in JWKS.
3. Start signing new tokens with the new private key.
4. Keep the previous public key available while old tokens remain valid.
5. Remove the old key after the transition period.

Never remove a key while legitimate tokens signed with that key are still expected to be accepted.

Q15. What is token revocation?

Token revocation means making a token unusable before its expiration time.

JWT is often validated locally, so it is not automatically invalidated when the user logs out.

Common solutions:

- Short-lived access tokens.
- Refresh-token revocation.
- Token denylist using jti.
- Token introspection.
- Account/session version checks.

Q16. How do you implement logout with JWT?

A typical approach:

1. Revoke the refresh token.
2. Remove the refresh token from secure client storage.
3. Optionally add the access token's jti to a denylist until expiration.
4. Reject subsequent requests using revoked tokens.

Simply deleting the JWT from the frontend does not invalidate a stolen copy.

Q17. Can JWT be modified?

The payload can be modified, but modifying a signed JWT invalidates its signature.

The server detects this when it verifies the signature.

For example, an attacker changes:

json

{
  "role": "USER"
}

to:

json

{
  "role": "ADMIN"
}

The modified token will fail signature verification unless the attacker can produce a valid signature using the trusted signing key.

Q18. Can JWT be stolen?

Yes.

JWT is a bearer credential: anyone possessing a valid token may be able to use it.

Protect it through:

- HTTPS.
- Secure token storage.
- Short access-token lifetime.
- Refresh-token rotation.
- XSS and CSRF defenses appropriate to the storage mechanism.
- Never logging full tokens.

Q19. What is the difference between JWS and JWE?

JWS | JWE
JSON Web Signature | JSON Web Encryption
Protects integrity and authenticity | Provides confidentiality
Payload is generally readable | Payload is encrypted
Common for access tokens | Used when encrypted claims are required

Q20. Can we store roles in JWT?

Yes.

Example:

json

{
  "sub": "john",
  "roles": ["USER", "ADMIN"]
}

Spring Security can convert these roles into GrantedAuthority objects.

However, role changes do not automatically update an already-issued JWT. Use short token lifetimes or an additional authorization strategy when immediate permission changes are required.

Part 5: Spring Security implementation questions

Q21. What is Spring Security's SecurityContext?

SecurityContext stores the currently authenticated user's security information.

It contains an Authentication object.

Example:

java

Authentication authentication =
    SecurityContextHolder.getContext()
        .getAuthentication();

String username = authentication.getName();

Collection<? extends GrantedAuthority> authorities =
    authentication.getAuthorities();

It is normally associated with the current request's security execution context.

Q22. What is GrantedAuthority?

GrantedAuthority represents a permission or authority assigned to an authenticated user.

Example:

java

new SimpleGrantedAuthority("ROLE_ADMIN");
new SimpleGrantedAuthority("READ_PRODUCTS");

Spring Security uses these authorities for access-control decisions.

Q23. Difference between hasRole and hasAuthority?

java

.hasRole("ADMIN")

Spring checks:

text

ROLE_ADMIN

But:

java

.hasAuthority("ADMIN")

Spring checks exactly:

text

ADMIN

This is a very common cause of HTTP 403.

Q24. What is OncePerRequestFilter?

It is a Spring Security filter base class designed to execute a filter once per request dispatch under its normal filtering conditions.

It is commonly used in custom authentication implementations.

However, when using Spring Security OAuth2 Resource Server, you generally don't need to write your own JWT validation filter. Spring already provides the bearer-token authentication flow.

Q25. What is JwtDecoder?

JwtDecoder is the Spring Security component responsible for decoding and validating JWTs.

Example:

java

@Bean
JwtDecoder jwtDecoder() {

    return NimbusJwtDecoder
        .withJwkSetUri(
            "https://auth.example.com/.well-known/jwks.json"
        )
        .build();
}

For production, also configure and validate the expected issuer and audience, rather than relying only on signature verification.

Q26. What is JwtAuthenticationConverter?

It converts a validated JWT into an authenticated Spring Security token with the appropriate authorities.

Example:

java

@Bean
JwtAuthenticationConverter jwtAuthenticationConverter() {

    JwtGrantedAuthoritiesConverter authoritiesConverter =
        new JwtGrantedAuthoritiesConverter();

    authoritiesConverter.setAuthoritiesClaimName("roles");
    authoritiesConverter.setAuthorityPrefix("ROLE_");

    JwtAuthenticationConverter converter =
        new JwtAuthenticationConverter();

    converter.setJwtGrantedAuthoritiesConverter(
        authoritiesConverter
    );

    return converter;
}

This is useful when your JWT contains a custom roles claim.

Q27. How do you validate JWT issuer and audience?

Issuer validation confirms who created the token.

Audience validation confirms that the token is intended for your service.

Example:

java

@Bean
JwtDecoder jwtDecoder() {

    String jwksUri =
        "https://auth.example.com/.well-known/jwks.json";

    NimbusJwtDecoder decoder =
        NimbusJwtDecoder.withJwkSetUri(jwksUri).build();

    OAuth2TokenValidator<Jwt> issuerValidator =
        JwtValidators.createDefaultWithIssuer(
            "https://auth.example.com"
        );

    OAuth2TokenValidator<Jwt> audienceValidator =
        jwt -> {
            if (jwt.getAudience().contains("product-service")) {
                return OAuth2TokenValidatorResult.success();
            }

            return OAuth2TokenValidatorResult.failure(
                new OAuth2Error(
                    "invalid_token",
                    "Invalid audience",
                    null
                )
            );
        };

    decoder.setJwtValidator(
        new DelegatingOAuth2TokenValidator<>(
            issuerValidator,
            audienceValidator
        )
    );

    return decoder;
}

This is an important production detail: a token valid for Order Service should not automatically be accepted by Payment Service.

Q28. Can we validate JWT without calling Authentication Service every time?

Yes.

With signed JWTs, a resource server can verify the signature using a trusted public key and validate claims locally.

It generally does not need to call Authentication Service for every request.

However, it may need to fetch or refresh signing keys periodically, and online checks may be required for revocation or opaque-token introspection.

Q29. What happens when the public key changes?

The JWT might fail validation if the resource server has only the old public key.

Use JWKS-based key distribution and key rotation.

Spring Security's Nimbus decoder supports retrieving and selecting signing keys from a JWKS endpoint.

Q30. What is the difference between authentication and authorization?

Authentication | Authorization
Identifies user | Checks user permissions
Validates credentials/token | Checks roles and authorities
Failure usually 401 | Failure usually 403
Example: Is this JWT valid? | Example: Can USER access ADMIN API?

Part 6: Real-world JWT scenario-based interview questions

These are especially important for experienced Spring Boot and microservices developer interviews.

Q31. JWT is valid, but the API returns HTTP 403. Why?

Possible reasons:

- User doesn't have the required role.
- ROLE_ADMIN versus ADMIN mismatch.
- @PreAuthorize rejects access.
- Missing CSRF token.
- Resource ownership validation fails.
- API Gateway authorization rejects the request.

Solution: Check the SecurityContext, granted authorities, method-level security and Gateway rules.

Q32. JWT is valid in User Service but invalid in Product Service. Why?

Possible reasons:

1. Both services use different signing secrets.
2. Product Service has an incorrect public key.
3. Issuer validation differs.
4. Audience doesn't include Product Service.
5. Algorithm configuration differs.
6. The token has expired.

Solution: Use a centralized identity provider, consistent issuer configuration and JWKS-based public-key distribution.

Q33. What happens if Authentication Service goes down?

If Product Service already has the required trusted public key, it can continue validating existing JWTs locally.

However:

- New logins may fail.
- Refresh-token requests may fail.
- Signing-key rotation may be delayed.
- Revocation checks may be affected.

This is one reason JWT-based authentication can improve microservice availability.

Q34. A user changes their password. Does the existing JWT become invalid?

Not automatically.

A JWT remains valid until expiration unless you implement additional revocation or account-version checks.

Possible solutions:

- Revoke refresh tokens.
- Use short-lived access tokens.
- Maintain a token-version or session-version check.
- Use a denylist for immediate revocation.

Q35. A user is removed from the ADMIN role. What happens to their existing JWT?

If ADMIN is embedded in the JWT, the token may continue granting ADMIN access until it expires.

Solutions:

- Short-lived access tokens.
- Token revocation.
- Centralized permission checks for sensitive operations.
- Version-based invalidation.

Q36. What happens if the JWT signature is modified?

Signature validation fails.

Spring Security rejects the token and normally returns:

http

401 Unauthorized

Q37. Can two microservices share the same JWT?

Yes.

For example:

text

Client
  |
  v
Authentication Service
  |
  | Generates JWT
  |
  v
Client
  |
  |----> Product Service
  |
  |----> Order Service
  |
  |----> Inventory Service
  |
  |----> Payment Service

However, each service must validate that the token is intended for it and enforce its own permissions.

Q38. Should we send JWT through Kafka?

Usually, don't forward the original user JWT blindly through Kafka.

Instead:

- Pass the necessary user identity and authorization context in event metadata.
- Protect Kafka using authentication and ACLs.
- Preserve trusted producer identity and audit information.
- Use appropriate service-to-service authentication.

JWT is generally designed for request authentication, not as a universal event authorization mechanism.

Q39. What happens if the JWT algorithm is changed from RS256 to none?

The server must reject unsigned tokens.

Never trust the algorithm specified by an untrusted JWT header without enforcing an allowed algorithm policy.

Spring Security's decoder should be configured to accept only the expected signing algorithms.

Q40. How do you prevent JWT replay attacks?

A stolen bearer JWT can be reused until it expires or is revoked.

Mitigations include:

- Short-lived access tokens.
- TLS.
- Secure token storage.
- Token revocation.
- jti tracking where appropriate.
- Sender-constrained tokens, such as mutual-TLS-bound or DPoP tokens, where supported.

Part 7: JWT debugging questions

Q41. How do you debug JWT validation failures?

Check these in order:

1. Is the Authorization header present?
2. Does it start with Bearer ?
3. Is the JWT correctly formatted?
4. Is the signing algorithm allowed?
5. Is the signature valid?
6. Is the token expired?
7. Is the issuer correct?
8. Is the audience correct?
9. Are the expected roles present?
10. Is Spring Security mapping the roles correctly?

Useful logging configuration during development:

yaml

logging:
  level:
    org.springframework.security: DEBUG

Avoid enabling verbose security logs indiscriminately in production, and never log complete JWTs or secrets.

Q42. Why does Spring Security return 401 instead of 403?

Because the request failed authentication.

Examples:

- JWT missing.
- Invalid signature.
- Expired token.
- Incorrect issuer.
- Incorrect audience.

Q43. Why does Spring Security return 403 instead of 401?

Because the request is authenticated but access is denied.

Examples:

- Insufficient permissions.
- Role mismatch.
- CSRF validation failure.
- Resource-level authorization failure.

A CSRF rejection can also produce 403 even when authentication has not followed the usual bearer-token flow.

Q44. What happens if the JWT doesn't contain a roles claim?

Spring Security may still authenticate the token, but the user might have no application-specific authorities.

A protected endpoint requiring a particular role will return 403.

Q45. What is the difference between JWT validation and JWT decoding?

- Decoding: Reading the JWT header and payload.
- Validation: Verifying signature and checking relevant claims and constraints.

Decoding alone does not establish trust.

Part 8: Production-level JWT security questions

Q46. What are the biggest JWT security mistakes?

Mistake | Correct approach
Storing passwords in JWT | Never store passwords
Accepting any signing algorithm | Enforce allowed algorithms
Ignoring expiration | Validate exp
Ignoring audience | Validate aud
Using weak secrets | Use strong cryptographic keys
Long-lived access tokens | Use short-lived access tokens
No refresh-token protection | Secure and rotate refresh tokens
Logging JWTs | Redact credentials and tokens
Assuming logout invalidates JWT | Implement revocation strategy

Q47. How do you secure JWT between microservices?

I would use:

1. HTTPS or mTLS.
2. Asymmetric signing such as RS256 or ES256.
3. JWKS for public-key distribution.
4. Issuer validation.
5. Audience validation.
6. Short-lived access tokens.
7. Service-specific authorization.
8. Secure key rotation.
9. Proper secret management.
10. Monitoring and auditing.

Q48. What is the difference between JWT and opaque tokens?

JWT | Opaque token
Contains encoded claims | Contains no directly readable claims
Can be locally validated | Usually requires introspection
Can reduce authentication-server calls | Often requires centralized validation
Revocation needs additional design | Centralized revocation is easier

Q49. What is token introspection?

Token introspection is an endpoint provided by an authorization server to determine whether a token is active.

Example:

http

POST /oauth2/introspect

A resource server can use it to check token status instead of independently validating a JWT.

It is particularly common with opaque access tokens.

Q50. How do you handle multiple roles and permissions?

Example JWT:

json

{
  "sub": "john",
  "roles": [
    "ADMIN",
    "USER"
  ],
  "permissions": [
    "READ_PRODUCT",
    "CREATE_ORDER",
    "DELETE_PRODUCT"
  ]
}

In Spring Security:

java

@PreAuthorize("hasRole('ADMIN')")
public void deleteUser() {
    // Admin-only operation
}

Or:

java

@PreAuthorize("hasAuthority('READ_PRODUCT')")
public void getProducts() {
    // Permission-based access
}

Roles represent broader access categories; authorities can represent individual permissions.

Part 9: Important JWT tools and technologies

[Spring Security] JWT 로그인 흐름 이해하기 — 린구의 개발자 되기

Spring Security

Authentication, authorization and JWT resource-server validation.

Official JWT documentation (https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html?utm_source=chatgpt.com)

Keycloak

Keycloak

Identity management, login, token generation, roles and refresh tokens.

Official documentation (https://www.keycloak.org/documentation?utm_source=chatgpt.com)

Auth0 Logo PNG Vector (SVG) Free Download

Auth0

Managed authentication and authorization.

Official documentation (https://auth0.com/docs?utm_source=chatgpt.com)

JWT(JSON Web Token)란 무엇인가? | 프로의 개발일지

JWT.io

Decode and inspect JWT structure. Never paste real production tokens into public debugging websites.

JWT debugger (https://jwt.io/?utm_source=chatgpt.com)

Part 10: JWT interview revision sheet

These are the concepts I would prioritize before a Spring Boot microservices interview.

Priority | Topic | Must know
High | JWT structure | Header, Payload, Signature
High | JWT validation | Signature, expiry, issuer, audience
High | Spring Security | JwtDecoder, SecurityContext
High | 401 vs 403 | Authentication vs authorization
High | HS256 vs RS256 | Symmetric vs asymmetric
High | Roles and authorities | ROLE_ prefix
High | Refresh tokens | Token renewal and rotation
Medium | JWKS | Public-key distribution
Medium | Logout | Token revocation
Medium | Key rotation | Signing-key lifecycle
Medium | OAuth2 | Authorization framework
Medium | Token introspection | Active-token checks

Part 11: Practice interview

Test yourself with these five real-world scenarios.

JWT advanced interview test

5 questions

1. Product Service receives a JWT signed with RS256. Which key should it use to verify the signature?

Authentication Service private key

Authentication Service public key

A random shared secret

2. JWT has a valid signature and expiration, but its audience is order-service. Product Service receives it. What should happen?

Accept automatically

Reject because the audience is incorrect

Change the audience automatically

3. User logs out, but their access JWT has not expired. Is it automatically invalid?

Yes, always

No, not without a revocation or invalidation mechanism

Only if the database is restarted

4. What happens if the JWT contains ADMIN but Spring expects ROLE_ADMIN?

Always 200

Authorization may fail with 403

JWT signature becomes invalid

5. Authentication Service goes down. Can Product Service validate previously issued JWTs?

No, every JWT requires a live Authentication Service call

Yes, if it has the required trusted public key and validation configuration

Only if it disables signature verification

 Submit answers

My recommended learning order

For a strong Spring Boot microservices interview, study JWT in this order:

1. JWT structure and signature verification.
2. Spring Security filter chain.
3. JwtDecoder and JwtAuthenticationConverter.
4. Authentication versus authorization.
5. Roles, permissions and @PreAuthorize.
6. HS256 versus RS256.
7. Refresh tokens and revocation.
8. JWKS and key rotation.
9. JWT validation across microservices.
10. OAuth2 and OpenID Connect.

The most important interview statement to remember:

"Spring Security receives a bearer token through its security filter chain. The BearerTokenAuthenticationFilter extracts the JWT and delegates authentication to the AuthenticationManager. The JwtAuthenticationProvider uses JwtDecoder to validate the signature and configured claims. After successful validation, Spring creates an authenticated JwtAuthenticationToken, converts its claims into GrantedAuthority objects and stores the authentication in the SecurityContext. Authorization rules then decide whether the user can access the requested endpoint."

This answer demonstrates that you understand both JWT internals and the actual Spring Security execution flow.
