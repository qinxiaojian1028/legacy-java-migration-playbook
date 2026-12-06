# Java 8 → 17 / Spring Boot 2.7 → 3.2 Migration Playbook

> The migration path I wished existed. Written from the errors, not from the
> release notes.

**Status:** documentation complete. Reference implementation in progress.
**Scope:** a typical multi-module Spring Boot service moving from Java 8 /
Boot 2.7 to Java 17 / Boot 3.2.

---

## Why this exists

Most legacy Java upgrades do not fail on business logic. They fail on:

- dependencies nobody remembers are in the build,
- `javax` → `jakarta` changes that only surface at runtime,
- serialization and fetch behaviour that changed silently,
- and the fact that the person who wrote the code is gone.

Every upgrade I've seen hit the same dozen walls, and every one of them is
undocumented in the official migration guides. So this is the list.

It is **not** a client case study. It is a study project, with a runnable
reference implementation added as I go.

---

## Start here

| Document | What's in it |
|---|---|
| [docs/dependency-matrix.md](docs/dependency-matrix.md) | 18 dependencies: what blocks the upgrade, and what replaces it |
| [docs/compile-errors.md](docs/compile-errors.md) | 30+ compile errors with the exact fix, in the order they appear |
| [docs/runtime-issues.md](docs/runtime-issues.md) | 10 failures that compile fine and break in production |

另外做了个 Cron 表达式在线生成器：https://www.cronquick.com
---



## Versions

| | Before | After |
|---|---|---|
| Java | 8 | 17 |
| Spring Boot | 2.7.18 | 3.2.x |
| Spring Framework | 5.3 | 6.1 |
| Spring Security | 5.7 | 6.2 |
| Hibernate | 5.6 | 6.4 |
| Servlet API | 4.0 (`javax`) | 6.0 (`jakarta`) |
| Tomcat | 9.0 | 10.1 |
| JUnit | 4.13 | 5.10 |
| Build | Maven 3.8 | Maven 3.9 |

---

## The order that works

Do it in this order. Doing it out of order is why upgrades stall for months.

1. **Freeze.** Tag the current release. You need a known-good rollback point.
2. **Build tool first.** Upgrade Maven/Gradle and the compiler plugin before
   touching a single dependency.
3. **Java version, no libraries.** Bump `java.version` to 17 and fix only
   language-level breakage. Do not touch Spring yet.
4. **Spring Boot 2.7 → 3.x, one dependency per commit.** This is the slow part.
5. **`javax` → `jakarta`.** Mechanical but wide. Its own commit, so the diff is
   reviewable.
6. **Spring Security 6.** The one that breaks behaviour, not just compilation.
7. **Runtime verification.** Health, then read, then write, then auth, then the
   scheduled jobs.

Each step ends with a green build and a running app. If a step can't be green,
revert it and split it.

---

## Repository layout

```
.
├── docs/
│   ├── dependency-matrix.md
│   ├── compile-errors.md
│   └── runtime-issues.md
└── README.md
```

The reference implementation (`app/`) is being added incrementally. Each commit
will correspond to one step of the migration order above, so the history itself
is readable as a tutorial.

---

## The three rules

1. **One dependency per commit.** Otherwise you cannot bisect the breakage.
2. **Integration tests before, not after.** Three is enough: read, write, auth.
3. **Never migrate schema and code in the same deploy.** They roll back at
   different speeds.

---

## License

MIT for the reference implementation. Documentation is free to reuse with
attribution.
