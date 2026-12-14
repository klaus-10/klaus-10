# Klaus Shala

I'm a backend engineer at [Satispay](https://www.satispay.com/). I work on payments for businesses, from subscription billing and payout reports to investigating slow PostgreSQL queries in production. My day-to-day stack is Java, Spring Boot, PostgreSQL and AWS.

## Selected personal projects

**PostgreSQL JSONB for Spring Data JDBC**  
I wrote converters that bind JSON as PostgreSQL's `jsonb` type. The integration tests use Testcontainers to check that PostgreSQL can query a field inside the stored document. A simple string round trip could miss double encoding.

**Sensitive data masking for Logback**  
I built a test harness that loads an application's logging configuration and checks the JSON it emits. The tests cover sensitive values in messages and stack traces, as well as identifiers that should stay readable for debugging.

**Exception mapping for Spring MVC**  
Each feature defines how its exceptions map to HTTP responses. A shared handler applies those rules and keeps internal error details out of generic server error responses.

**Local inference gateway** · In progress  
I'm building a Java WebFlux gateway for Ollama. The first version handles non-streaming requests and translates provider failures into stable API errors. I use a stub server to test malformed responses and unavailable backends.
