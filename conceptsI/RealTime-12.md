If your Login API receives 50,000 requests per minute, you need to design it to handle high traffic without slowing down, crashing, or compromising security.

50,000 requests per minute is approximately:

\frac{50,000}{60} = 833.33

So your API receives approximately 833 requests per second on average.

I would approach this as a high-traffic system design problem, using Spring Boot and microservices.

1. High-level architecture

Clients / Mobile Apps / Web

50,000 requests per minute

Load Balancer

Distributes incoming traffic

API Gateway

Rate limiting, authentication, routing

Login Instance 1

Login Instance 2

Login Instance 3

Redis

Rate limits / temporary data

Database

User credentials

2. What changes would I make?

A. Horizontal scaling

Don't depend on one Spring Boot instance.

Run multiple instances behind a load balancer.

For example:

- Instance 1 handles some requests.
- Instance 2 handles some requests.
- Instance 3 handles some requests.
- Automatically add instances when traffic increases.

Technologies:

- Kubernetes HPA.
- AWS Auto Scaling.
- NGINX.
- AWS Application Load Balancer.

Important: Keep login instances stateless so any instance can process any login request.

B. Implement Redis-based rate limiting

Imagine an attacker sends thousands of login requests for the same account.

You need to prevent brute-force attacks.

Use Redis to maintain distributed rate limits across all Login Service instances.

Example policy:

- Limit repeated login attempts per account.
- Limit suspicious traffic per IP.
- Apply temporary progressive delays or account protections.
- Use CAPTCHA or additional verification when risk increases.

Do not rely only on IP addresses because many legitimate users can share an IP.

C. Optimize database queries

Login APIs frequently access the user table.

Avoid full table scans.

Create an index on the normalized, unique login identifier.

Example:

sql

CREATE UNIQUE INDEX idx_user_email
ON users(email);

Use connection pooling with HikariCP.

Example:

yaml

spring:
  datasource:
    hikari:
      maximum-pool-size: 30
      minimum-idle: 10
      connection-timeout: 2000

These values are starting points, not universal production settings. Tune them according to database capacity and load testing.

D. Use JWT after successful login

Once credentials are verified:

1. Generate an access token.
2. Return it to the client.
3. Validate the token locally on subsequent requests.
4. Avoid querying the user database for every authenticated API request.

Use short-lived access tokens and a secure refresh-token strategy.

Important: JWT does not eliminate database access during login itself. It reduces repeated authentication lookups for subsequent requests.

E. Optimize password verification

Password verification is CPU-intensive because secure password hashing algorithms deliberately consume resources.

Use:

- BCrypt or Argon2.
- Properly calibrated work factors.
- CPU monitoring.
- Protection against excessive concurrent authentication attempts.

Never store plain-text passwords.

Also, don't cache passwords in Redis.

F. Add database connection pooling

Suppose you have 10 Login Service instances.

If each instance opens 100 database connections, that's 1,000 connections.

Your database might not support that many.

Use HikariCP and calculate connection limits based on actual database capacity.

Don't blindly increase the connection pool.

G. Use caching carefully

Redis can help cache:

- Account lockout counters.
- Rate-limit counters.
- Temporary OTP verification state.
- Revoked-token information, when required.

Avoid caching password hashes as a shortcut to authentication.

H. Add monitoring and observability

At 50,000 requests per minute, monitoring is essential.

Track:

Metric | What to monitor
Throughput | Requests per second
Latency | P95 and P99 response times
Error rate | HTTP 4xx and 5xx
CPU | Login instances
Memory | JVM heap
Database | Connections and query latency
Redis | Latency and memory
Security | Failed login attempts and suspicious IPs

Tools:

- Prometheus.
- Grafana.
- ELK / OpenSearch.
- Micrometer.
- OpenTelemetry.

3. Spring Boot implementation examples

Let's look at some important implementation pieces.

A. Enable stateless security

java

@Configuration
@EnableWebSecurity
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
            .authorizeHttpRequests(auth ->
                auth
                    .requestMatchers("/auth/login").permitAll()
                    .anyRequest().authenticated()
            )
            .build();
    }
}

For browser-based applications, configure CSRF appropriately rather than disabling it indiscriminately.

B. Login Service

java

@Service
public class AuthService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public AuthService(
            UserRepository userRepository,
            PasswordEncoder passwordEncoder) {

        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    public boolean login(String email, String password) {

        User user = userRepository.findByEmail(email)
            .orElseThrow(() ->
                new BadCredentialsException("Invalid credentials")
            );

        if (!passwordEncoder.matches(
                password,
                user.getPassword())) {

            throw new BadCredentialsException(
                "Invalid credentials"
            );
        }

        return true;
    }
}

In a real application, issue an access token after successful authentication and enforce account lockout and risk controls.

C. Configure password encoder

java

@Configuration
public class PasswordConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }
}

The work factor should be benchmarked on your production hardware.

D. Add distributed rate limiting

Use Redis-backed rate limiting at the API Gateway or authentication layer.

For example, using Spring Cloud Gateway with Redis:

yaml

spring:
  cloud:
    gateway:
      routes:
        - id: auth-service
          uri: http://localhost:8081
          predicates:
            - Path=/auth/**
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 20
                redis-rate-limiter.burstCapacity: 40
                key-resolver: "#{@ipKeyResolver}"

This is an illustrative per-key rate limit. Production authentication should also apply account-based and broader abuse controls, not just IP-based limits.

4. How would you handle sudden traffic spikes?

Suppose traffic suddenly increases from 833 requests/second to 5,000 requests/second.

I would:

1. Scale Login Service horizontally.
2. Use autoscaling based on CPU, request rate and latency.
3. Protect the database with connection limits.
4. Apply distributed rate limiting.
5. Reject abusive traffic early.
6. Use load shedding when capacity is exhausted.
7. Monitor P95/P99 latency and error rates.

Day 52: Kubernetes and Containerization for Task Schedulers

javatsc.substack.com (https://javatsc.substack.com/p/day-52-kubernetes-and-containerization?utm_source=chatgpt.com)

Do not assume adding more application instances will always solve the problem. If the database is the bottleneck, adding instances can make the situation worse.

5. How would you test 50,000 requests per minute?

Use a load-testing tool such as Apache JMeter or k6.

Example k6 script:

javascript


import http from 'k6/http';
import { check } from 'k6';

export const options = {
    scenarios: {
        login_load: {
            executor: 'constant-arrival-rate',
            rate: 833,
            timeUnit: '1s',
            duration: '2m',
            preAllocatedVUs: 200,
            maxVUs: 2000
        }
    }
};

export default function () {

    const payload = JSON.stringify({
        email: 'test@example.com',
        password: 'TestPassword123!'
    });

    const response = http.post(
        'http://localhost:8081/auth/login',
        payload,
        {
            headers: {
                'Content-Type': 'application/json'
            }
        }
    );

    check(response, {
        'status is 200': (r) => r.status === 200
    });
}


Use dedicated test accounts and a controlled environment. Do not run load tests against a real production login endpoint without authorization.

6. Final architecture and technology choices

Layer | Technology
Load balancing | NGINX / AWS ALB
API Gateway | Spring Cloud Gateway
Authentication | Spring Security
Password hashing | BCrypt / Argon2
Distributed rate limiting | Redis
Database | PostgreSQL / MySQL
Connection pooling | HikariCP
Token authentication | JWT
Autoscaling | Kubernetes HPA
Monitoring | Prometheus + Grafana
Load testing | JMeter / k6

7. Interview-ready answer

If the interviewer asks:

"Your Login API receives 50,000 requests per minute. What would you do?"

You can answer:

"First, 50,000 requests per minute means approximately 833 requests per second on average.

I would start by load testing the application and identifying bottlenecks.

I would deploy multiple stateless Spring Boot instances behind a load balancer and use horizontal autoscaling.

I would use Redis-based distributed rate limiting to prevent brute-force attacks and credential stuffing.

I would optimize database access using indexed login identifiers and HikariCP connection pooling.

I would use BCrypt or Argon2 for secure password verification and issue JWT access tokens after successful authentication.

I would monitor CPU, memory, database connections, P95/P99 latency and error rates using Prometheus and Grafana.

Finally, I would test the system under normal traffic, peak traffic and sudden traffic spikes."

8. Test your system design knowledge

High-traffic Login API quiz

1. 50,000 requests per minute is approximately how many requests per second?

83

833

5,000

2. Why use Redis for rate limiting?

To store plain-text passwords

To maintain distributed counters across multiple instances

To replace the database entirely

3. Why make Login Service stateless?

To support horizontal scaling

To eliminate password hashing

To avoid authentication

4. What happens if you increase application instances but the database is already overloaded?

Performance always improves

Database pressure can become worse

Database connections disappear

Submit answers

Key takeaway: For high-traffic APIs, think about horizontal scaling, database bottlenecks, distributed rate limiting, security, and observability—not just increasing the number of Spring Boot instances.
