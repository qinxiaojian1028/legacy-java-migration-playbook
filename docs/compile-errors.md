# Compile errors → fixes

The errors that actually appear, roughly in the order they appear.

Working method: run `mvn -q compile` after each dependency change. Do not fix
more than one library at a time — you will not be able to tell what caused what.

---

## 1. Package renames (`javax` → `jakarta`)

| Error | Fix |
|---|---|
| `package javax.servlet.http does not exist` | `import jakarta.servlet.http.*` |
| `package javax.servlet does not exist` | `import jakarta.servlet.*` |
| `package javax.persistence does not exist` | `import jakarta.persistence.*` |
| `package javax.validation.constraints does not exist` | `import jakarta.validation.constraints.*` |
| `package javax.annotation does not exist` | `import jakarta.annotation.*` |
| `package javax.mail does not exist` | `import jakarta.mail.*` |
| `package javax.xml.bind does not exist` | Add `jakarta.xml.bind-api` + a runtime impl |

Bulk rename is safe here — this is a pure namespace change:

```bash
grep -rl 'javax\.\(servlet\|persistence\|validation\|annotation\|mail\)' src \
  | xargs sed -i 's/javax\.\(servlet\|persistence\|validation\|annotation\|mail\)/jakarta.\1/g'
```

**Do not** bulk-rename `javax.sql`, `javax.crypto`, `javax.net` — those are still
`javax` and are part of the JDK.

---

## 2. Spring Security 5 → 6

| Error | Fix |
|---|---|
| `cannot find symbol: class WebSecurityConfigurerAdapter` | Replace with a `SecurityFilterChain` `@Bean` |
| `cannot find symbol: method antMatchers(String...)` | `requestMatchers(...)` |
| `cannot find symbol: method authorizeRequests()` | `authorizeHttpRequests(...)` |
| `cannot find symbol: method and()` | Rewrite the chain with lambdas |
| `cannot find symbol: EnableGlobalMethodSecurity` | `@EnableMethodSecurity` |
| `cannot find symbol: class AuthenticationManagerBuilder` (in a config) | Build the `AuthenticationManager` as a bean |

```java
// Before
@Configuration
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
            .antMatchers("/public/**").permitAll()
            .anyRequest().authenticated()
            .and()
            .formLogin();
    }
}

// After
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated())
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
}
```

---

## 3. Hibernate 5 → 6

| Error | Fix |
|---|---|
| `cannot find symbol: @TypeDef` / `@TypeDefs` | Removed. Use `@Type` / `@JdbcTypeCode` on the field |
| `cannot find symbol: org.hibernate.annotations.Type` | `@JdbcTypeCode(SqlTypes.JSON)` for JSON columns |
| `cannot find symbol: class SQLDialect` variants | `org.hibernate.dialect.*` renamed; check the new package |
| `no suitable method found for setParameter(String,Object)` | Hibernate 6 narrowed overloads — cast the value explicitly |
| `cannot find symbol: method uniqueResult()` | Use `getSingleResult()` / `getSingleResultOrNull()` |
| `@TypeDef` on the entity class | Move to field-level `@Type` |

---

## 4. Spring Framework 6

| Error | Fix |
|---|---|
| `cannot find symbol: class WebMvcConfigurerAdapter` | `implements WebMvcConfigurer` |
| `@ConstructorBinding` not allowed on a constructor | Remove it — single-constructor binding is implicit |
| `cannot find symbol: method setUseSuffixPatternMatch` | Removed with the old path matcher |
| `cannot find symbol: class WebMvcConfigurerAdapter` (test config) | Same fix |

---

## 5. Other

| Error | Fix |
|---|---|
| `package springfox.documentation.* does not exist` | Replace with `springdoc-openapi` 2.x |
| `cannot find symbol: JAXBContext` | Add `jakarta.xml.bind-api` + `jaxb-runtime` |
| `invalid target release: 17` | Upgrade the compiler plugin and JDK |
| `unmappable character for encoding ASCII` | Set `project.build.sourceEncoding=UTF-8` |
| `JUnit 4 annotations not picked up` | Add `junit-vintage-engine`, or migrate to Jupiter |
| `cannot access org.springframework.core.env.Environment` | Stale jar on the classpath — `mvn dependency:tree` and fix the conflict |
| `class file has wrong version 61.0` | A dependency was compiled for 17 but you're building on 11 |
| `cannot find symbol: javax.annotation.PostConstruct` | `jakarta.annotation.PostConstruct` (see section 1) |

---

## Counting progress

A useful sanity check: the number of compile errors should **fall monotonically**.
If it goes up after a change, you broke something else — revert that commit.

Target shape of the curve:

```
Boot 3 bump      ~400 errors   (all javax)
after rename      ~40 errors   (Security, Hibernate)
after Security    ~10 errors
after Hibernate     0 errors
```
