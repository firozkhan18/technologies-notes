A valid JWT does not guarantee access to an API.

JWT validation and authorization are two different things.

- Authentication: Who are you? Is your JWT valid?
- Authorization: Are you allowed to access this resource?

HTTP 403 means the user is authenticated (or otherwise identified), but access is forbidden by an authorization rule.

Let's understand with a Spring Boot + Spring Security example.

1. Real-world scenario

Suppose you have an e-commerce application.

A user logs in successfully and receives this JWT:

json

{
  "sub": "john",
  "role": "USER",
  "exp": 1893456000
}

Now the user calls:

http

GET /admin/users
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...

JWT is valid, but the endpoint requires ADMIN.

JWT validation

SUCCESS

Signature, expiration and token validity checked.

Authorization

FAILED

USER role does not have ADMIN permission.

HTTP response

403 Forbidden

2. Seven common reasons for HTTP 403

Reason | Explanation
1. Wrong role | USER tries accessing ADMIN API
2. Missing authority | Required permission isn't present
3. Role prefix mismatch | ADMIN vs ROLE_ADMIN
4. Method security | @PreAuthorize rejects the user
5. CSRF enabled | POST/PUT/DELETE request lacks a valid CSRF token
6. Ownership validation | User tries accessing another user's resource
7. Gateway authorization | API Gateway rejects the request

Let's examine the most common Spring Security mistakes.

3. Problem 1: Role prefix mismatch

Suppose your JWT contains:

json

{
  "sub": "john",
  "roles": ["ADMIN"]
}

But Spring Security expects:

text

ROLE_ADMIN

Your configuration:

java

.requestMatchers("/admin/**")
.hasRole("ADMIN")

Spring internally checks for:

text

ROLE_ADMIN

If your JWT converter creates an authority named ADMIN instead, authorization fails.

Solution:

Convert roles correctly.

java

List<GrantedAuthority> authorities =
    roles.stream()
        .map(role -> new SimpleGrantedAuthority(
            role.startsWith("ROLE_")
                ? role
                : "ROLE_" + role
        ))
        .toList();

Alternatively, use hasAuthority("ADMIN") if you intentionally use the authority name ADMIN without a prefix.

4. Problem 2: @PreAuthorize blocks access

Consider this controller:

java

@RestController
@RequestMapping("/admin")
public class AdminController {

    @GetMapping("/users")
    @PreAuthorize("hasRole('ADMIN')")
    public String getUsers() {

        return "All users";
    }
}

Your JWT contains:

json

{
  "sub": "john",
  "roles": ["USER"]
}

The JWT is valid, but the method requires ADMIN.

Result:

http

HTTP/1.1 403 Forbidden

Solution: Give the user the appropriate permission only if they are genuinely authorized. Do not simply remove the security annotation to eliminate the error.

5. Problem 3: CSRF protection

This is a very common Spring Security interview question.

Suppose your API receives:

http

POST /orders

The JWT is valid, but the request doesn't contain the required CSRF token.

Spring Security may return HTTP 403.

For a stateless API that exclusively uses bearer tokens in the Authorization header and does not authenticate through automatically attached browser credentials, CSRF protection can generally be disabled.

Example:

java

@Bean
public SecurityFilterChain securityFilterChain(
        HttpSecurity http) throws Exception {

    return http
        .csrf(csrf -> csrf.disable())
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/auth/**").permitAll()
            .requestMatchers("/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated()
        )
        .sessionManagement(session -> session
            .sessionCreationPolicy(
                SessionCreationPolicy.STATELESS
            )
        )
        .build();
}

Important: If authentication uses cookies or other automatically attached credentials, CSRF protection may still be necessary. Configure it based on your authentication mechanism.

6. Complete Spring Boot example

Let's implement JWT authentication and role-based authorization correctly.

Project structure

text

jwt-demo/
 └── src/main/java/com/demo/
      ├── JwtDemoApplication.java
      ├── SecurityConfig.java
      ├── JwtAuthConverter.java
      └── AdminController.java

A. SecurityConfig.java

This example uses Spring Security OAuth2 Resource Server, which validates JWT signatures and standard token claims.

Maven dependency:

xml

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>

Configure a JWT issuer in application.yml:

yaml

spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://your-identity-provider.example.com

Replace this with your real identity provider's issuer URI.

Security configuration:

java

@Configuration
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http,
            JwtAuthConverter converter) throws Exception {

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
                oauth.jwt(jwt ->
                    jwt.jwtAuthenticationConverter(converter)
                )
            )

            .build();
    }
}

B. JWT authority converter

JwtAuthConverter.java

This extracts roles from the JWT claim named roles.

java

@Component
public class JwtAuthConverter
        implements Converter<Jwt, AbstractAuthenticationToken> {

    @Override
    public AbstractAuthenticationToken convert(Jwt jwt) {

        List<String> roles =
            jwt.getClaimAsStringList("roles");

        if (roles == null) {
            roles = Collections.emptyList();
        }

        List<GrantedAuthority> authorities =
            roles.stream()
                .map(role -> new SimpleGrantedAuthority(
                    role.startsWith("ROLE_")
                        ? role
                        : "ROLE_" + role
                ))
                .toList();

        return new JwtAuthenticationToken(
            jwt,
            authorities,
            jwt.getSubject()
        );
    }
}

C. AdminController.java

java

@RestController
@RequestMapping("/admin")
public class AdminController {

    @GetMapping("/users")
    @PreAuthorize("hasRole('ADMIN')")
    public String getUsers() {

        return "Admin can access all users";
    }
}

D. UserController.java

java

@RestController
@RequestMapping("/user")
public class UserController {

    @GetMapping("/profile")
    @PreAuthorize("hasRole('USER')")
    public String getProfile() {

        return "User profile";
    }
}

E. Main application

java

@SpringBootApplication
public class JwtDemoApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            JwtDemoApplication.class,
            args
        );
    }
}

7. Test the application

Suppose the JWT payload is:

json

{
  "sub": "john",
  "roles": ["USER"]
}

Request 1:

http

GET /user/profile
Authorization: Bearer YOUR_JWT

200 OKResponse:

text

User profile

Request 2:

http

GET /admin/users
Authorization: Bearer YOUR_JWT

403 ForbiddenReason: User has ROLE_USER, but the endpoint requires ROLE_ADMIN.

Now suppose the JWT contains:

json

{
  "sub": "john",
  "roles": ["ADMIN"]
}

The admin endpoint can now return:

200 OKThe token must still pass signature, issuer, audience and expiration validation.

8. Difference between HTTP 401 and HTTP 403

This is extremely important for interviews.

HTTP status | Meaning | Example
401 Unauthorized | Authentication failed or is missing | Invalid or expired JWT
403 Forbidden | Access denied | Valid JWT but insufficient permissions

Remember this flow

Client sends JWT

Validate JWT

Invalid401

ValidCheck permissions

Authorization check

Denied403

Allowed200

9. Interview-ready answer

If the interviewer asks, "JWT is valid, but the user gets HTTP 403. Why?"

Answer:

"JWT validation and authorization are separate processes.

A valid JWT confirms the user's identity, but the user might not have the required roles or authorities.

In Spring Security, common causes include role prefix mismatches such as ADMIN versus ROLE_ADMIN, missing authorities, @PreAuthorize restrictions, CSRF protection, resource ownership checks, or authorization rules at the API Gateway.

I would debug the SecurityContext, inspect the granted authorities, verify the JWT claims and check the SecurityFilterChain and method-level security configuration.

I would not simply disable authorization to fix the 403."

10. Test your understanding

Spring Security quiz

1. JWT is valid, but the user has USER role and accesses an ADMIN endpoint. What happens?

200 OK

401 Unauthorized

403 Forbidden

2. Spring Security has hasRole('ADMIN'). Which authority does it normally check?

ADMIN

ROLE_ADMIN

USER_ADMIN

3. What does HTTP 401 normally indicate?

Authentication is missing or invalid

User lacks an admin role

Database is unavailable

4. What is a common reason for HTTP 403 on a POST endpoint?

Missing required CSRF token

JWT has a valid signature

GET endpoint is public

Submit answers

Golden rule:

- 401 = Who are you? Authentication problem.
- 403 = You are identified, but you aren't allowed to do this. Authorization problem.
