# Runtime issues

Compilation passing means nothing. These are the failures that only appear when
the application starts, or worse, when a real request arrives.

Test method: boot the app, hit `/actuator/health`, then replay three real
requests — one read, one write, one authenticated.

---

## 1. Every request returns 404

**Symptom:** the app starts cleanly, health check is green, but all mapped
endpoints 404.

**Cause:** Spring 6 made `PathPatternParser` the default matcher, and trailing
slash matching is now **off by default**. `/api/orders/` no longer matches a
mapping declared as `/api/orders`.

**Fix (preferred):** declare both mappings explicitly.

```java
@GetMapping({"/api/orders", "/api/orders/"})
```

**Fix (temporary):** opt back into the old behaviour.

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void configurePathMatch(PathMatchConfigurer configurer) {
        configurer.setUseTrailingSlashMatch(true);
    }
}
```

If your clients append slashes, this is the single most likely outage.

---

## 2. Startup fails on a circular reference

**Symptom:** `The dependencies of some of the beans in the application context
form a cycle`.

**Cause:** Spring Boot 2.6 enabled `allow-circular-references=false` by default.
It was tolerated in 2.7 for some graphs and is fatal in 3.x.

**Fix:** break the cycle — inject a `Provider<T>`, an `ObjectProvider<T>`, or
move the shared logic into a third bean.

**Last resort only:**

```properties
spring.main.allow-circular-references=true
```

Treat this as a TODO, not a solution.

---

## 3. `LazyInitializationException` where there was none before

**Symptom:** reads that worked for years start throwing on a collection.

**Cause:** Hibernate 6 changed fetch and flush semantics; code that relied on
an open session outside the transaction now fails.

**Fix:** fix the fetch strategy (`JOIN FETCH`, entity graph, DTO projection).
Do not switch the association to `EAGER` — that trades an exception for an
N+1 problem.

---

## 4. Dates shift by hours

**Symptom:** timestamps come back one or two hours off, or the date rolls over.

**Cause:** Hibernate 6 and Jackson changed how they interpret the JDBC
timezone, and `java.util.Date` handling is stricter.

**Fix:**

```properties
spring.jackson.time-zone=UTC
hibernate.jdbc.time_zone=UTC
```

Then migrate the fields to `OffsetDateTime` / `Instant` and store everything as
`timestamptz`. Mixed `Date` and `LocalDateTime` is where the drift hides.

---

## 5. Multipart uploads return 400

**Symptom:** file uploads that worked now fail instantly with a 400.

**Cause:** Servlet 6 / Tomcat 10 multipart limits are stricter and
`max-file-size` defaults differ from your old container configuration.

**Fix:**

```properties
spring.servlet.multipart.max-file-size=20MB
spring.servlet.multipart.max-request-size=25MB
```

Verify against a real file, not a unit test with a `MockMultipartFile`.

---

## 6. `ClassNotFoundException: javax.xml.bind.*`

**Symptom:** works in tests, dies at runtime when serializing XML or SOAP.

**Cause:** JAXB was removed from the JDK in 11, and some library quietly assumed
it was there.

**Fix:** add both API and implementation.

```xml
<dependency>
  <groupId>jakarta.xml.bind</groupId>
  <artifactId>jakarta.xml.bind-api</artifactId>
</dependency>
<dependency>
  <groupId>org.glassfish.jaxb</groupId>
  <artifactId>jaxb-runtime</artifactId>
</dependency>
```

---

## 7. Custom interceptors and filters silently stop running

**Symptom:** no error, but logging/auth interceptors never fire.

**Cause:** the interceptor was registered with `AntPathMatcher` semantics while
Spring 6 dispatches through `PathPatternParser`.

**Fix:** re-register the path patterns, and add a log line in `preHandle` to
prove it runs. Interceptors that fail silently are the worst kind of bug.

---

## 8. Actuator endpoints return 404

**Cause:** endpoint exposure defaults changed.

**Fix:**

```properties
management.endpoints.web.exposure.include=health,info,metrics
management.endpoint.health.show-details=when_authorized
```

Also re-check that your security config permits the actuator paths — after the
Security 6 rewrite, a missing `requestMatchers` line breaks it.

---

## 9. Login fails even though nothing about auth changed

**Symptom:** correct credentials are rejected; password hashes look fine.

**Cause:** the `PasswordEncoder` bean resolution changed, or a delegating encoder
lost its `{bcrypt}` prefix handling.

**Fix:** verify the stored hash prefix and that exactly one `PasswordEncoder`
bean exists in the context.

---

## 10. Scheduled jobs run twice

**Cause:** `@EnableScheduling` in two `@Configuration` classes after a refactor,
or a component scanned from two packages.

**Fix:** keep it in one place, and log the job start with an instance id so a
duplicate is visible in the logs instead of in your database.

---

## Checklist before you call it done

- [ ] Health endpoint green
- [ ] One read request, byte-identical response vs. old app
- [ ] One write request, row verified in the database
- [ ] One authenticated request, 401 and 200 both verified
- [ ] One scheduled job fired exactly once
- [ ] One file upload succeeded
- [ ] Logs contain no new WARN about deprecated config
