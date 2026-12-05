# Dependency matrix: Java 8 / Spring Boot 2.7 → Java 17 / Spring Boot 3.2

Every dependency that blocks the upgrade, why it blocks it, and what replaces it.

Legend:

- **Rename** — package changed, no behavioural change. Mechanical.
- **Upgrade** — same library, major version. Read the migration notes.
- **Replace** — library is dead or incompatible. Pick a successor.
- **Add** — new dependency required (usually because the JDK dropped it).

| # | Dependency | Old | New | Kind | What breaks |
|---|---|---|---|---|---|
| 1 | `spring-boot-starter-*` | 2.7.18 | 3.2.x | Upgrade | Java 17 baseline; `javax` → `jakarta` across the board |
| 2 | `spring-framework` | 5.3 | 6.1 | Upgrade | `WebMvcConfigurerAdapter` gone; `PathPatternParser` is the default matcher |
| 3 | `javax.servlet-api` | 4.0.1 | `jakarta.servlet-api` 6.0 | Rename | Every servlet import |
| 4 | `javax.persistence-api` | 2.2 | `jakarta.persistence-api` 3.1 | Rename | Every entity import |
| 5 | `javax.validation` | 2.0.1 | `jakarta.validation` 3.0 | Rename | `@Valid`, `@NotNull`, custom validators |
| 6 | `javax.annotation` | 1.3.2 | `jakarta.annotation` 2.1 | Rename | `@PostConstruct`, `@Resource`, `@PreDestroy` |
| 7 | `javax.mail` | 1.6.2 | `jakarta.mail` 2.1 | Rename | `JavaMailSender` still works; raw `Session` code does not |
| 8 | `javax.xml.bind` | 2.3 | `jakarta.xml.bind` 4.0 | Add | Not in the JDK since 11 |
| 9 | `hibernate-core` | 5.6 | 6.4 | Upgrade | Query API, type system, `@TypeDef` removal |
| 10 | `spring-security-*` | 5.7 | 6.2 | Upgrade | `WebSecurityConfigurerAdapter` removed |
| 11 | `springfox-swagger2` | 3.0.0 | — | Replace | Dead. Use `springdoc-openapi-starter-webmvc-ui` 2.x |
| 12 | `junit` | 4.13.2 | `junit-jupiter` 5.10 | Upgrade | New annotations; add `junit-vintage-engine` if you can't migrate yet |
| 13 | `mockito-core` | 4.11 | 5.x | Upgrade | Inline mock maker is now the default |
| 14 | `spring-boot-maven-plugin` | 2.7 | 3.2 | Upgrade | Repackage phase behaviour |
| 15 | `tomcat` | 9.0 | 10.1 | Upgrade | Servlet 6, `jakarta` namespace |
| 16 | `jackson` | 2.13 | 2.15 | Upgrade | Minor, but date/time handling is worth a regression test |
| 17 | `log4j2` | 2.17 | 2.22 | Upgrade | Only if you use the log4j API directly |
| 18 | `groovy` | 3.x | 4.x | Upgrade | Only for `spring-boot-starter-groovy-templates` |

---

## How to find the real list for your project

Do not trust this table for your own repo. Generate it:

```bash
mvn dependency:tree -DoutputFile=deps.txt
```

Then grep for the things that actually matter:

```bash
grep -Ei 'javax|hibernate|springfox|spring-security' deps.txt
```

Sort by "how many modules depend on it" — the top 10 are your real work.

---

## Decision rules

1. **`javax.*` that ships with Spring or the JDK** → rename only. Do it in one
   commit so the diff is reviewable.
2. **Hibernate** → treat as a rewrite. Budget 2–3x your estimate.
3. **Anything from springfox** → replace. It has no `jakarta` release.
4. **Anything unmaintained since 2020** → find the successor before you start.
   This is where projects quietly die.
5. **Test libraries** → migrate them last, but write the golden-file tests first.

---

## Version pinning

Pin every upgrade in `pom.xml` explicitly, even the ones Spring Boot manages.
Reason: when the build breaks six months from now, you need to know which
version you actually shipped.

```xml
<properties>
  <java.version>17</java.version>
  <spring-boot.version>3.2.5</spring-boot.version>
  <hibernate.version>6.4.4.Final</hibernate.version>
</properties>
```
