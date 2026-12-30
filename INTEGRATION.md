# Integrating `slf4j-stable` into a project

This is a step-by-step guide for replacing direct SLF4J / Logback / legacy-logging
dependencies in a Maven project with the single `com.payneteasy:slf4j-stable` bundle.

It is written to be followed by an AI coding agent (Claude Code) or a human. Apply
the steps in order and verify the build at the end.

## What `slf4j-stable` provides

Adding this one dependency transitively brings in a coherent, version-aligned set of
logging libraries, so the consuming project should **not** declare them directly:

| Module           | Group          | Role                                    |
|------------------|----------------|-----------------------------------------|
| slf4j-api        | org.slf4j      | The logging API you code against        |
| logback-classic  | ch.qos.logback | The logging backend (implementation)    |
| logback-core     | ch.qos.logback | Logback core                            |
| jcl-over-slf4j   | org.slf4j      | Bridge: Jakarta Commons Logging → SLF4J |
| log4j-over-slf4j | org.slf4j      | Bridge: Log4j 1.x → SLF4J               |
| jul-to-slf4j     | org.slf4j      | Bridge: `java.util.logging` → SLF4J     |

> Requires **Java 21+** (matches the bundle's build target).

## Step 1 — Add the dependency and repository

In the consuming project's `pom.xml`, add the dependency:

```xml
<dependency>
    <groupId>com.payneteasy</groupId>
    <artifactId>slf4j-stable</artifactId>
    <version>1.0-7</version>
</dependency>
```

And the PaynetEasy Maven repository (if not already present):

```xml
<repository>
    <id>pne</id>
    <name>payneteasy repo</name>
    <url>https://maven.pne.io</url>
</repository>
```

> Always use the latest released `<version>` — check the
> [README](README.md) / repository for the current one rather than assuming `1.0-7`.

## Step 2 — Find direct logging dependencies to remove

Search the project for any directly-declared dependencies on the artifacts that
`slf4j-stable` already provides. These create version conflicts and duplicate
class warnings ("multiple SLF4J providers found") and must be removed.

Look for these `groupId:artifactId` pairs in every `pom.xml`:

**Provided by the bundle — remove the direct declaration:**
- `org.slf4j:slf4j-api`
- `ch.qos.logback:logback-classic`
- `ch.qos.logback:logback-core`
- `org.slf4j:jcl-over-slf4j`
- `org.slf4j:log4j-over-slf4j`
- `org.slf4j:jul-to-slf4j`
- `org.slf4j:slf4j-simple`, `org.slf4j:slf4j-log4j12`, `org.slf4j:slf4j-jdk14`
  — competing SLF4J providers; remove (the bundle binds Logback).

**Legacy logging implementations — remove and rely on the bridges instead:**
- `commons-logging:commons-logging` → covered by `jcl-over-slf4j`
- `log4j:log4j` (Log4j 1.x) → covered by `log4j-over-slf4j`
- `org.apache.logging.log4j:log4j-core` / `log4j-slf4j-impl` (Log4j 2.x)
  → remove; route Log4j 2 to SLF4J only if actually used (see Caveats).

A useful grep over a multi-module project:

```bash
grep -rnE 'slf4j|logback|commons-logging|log4j' --include=pom.xml .
```

## Step 3 — Remove or exclude them

For each match found in Step 2:

1. If it is a **direct** `<dependency>`, delete that block.
2. If it arrives **transitively** from a third-party library (e.g. some lib drags in
   `commons-logging` or `log4j`), add an `<exclusion>` to that library so only the
   bundle's bridges remain on the classpath. Example:

   ```xml
   <dependency>
       <groupId>com.example</groupId>
       <artifactId>some-lib</artifactId>
       <exclusions>
           <exclusion>
               <groupId>commons-logging</groupId>
               <artifactId>commons-logging</artifactId>
           </exclusion>
           <exclusion>
               <groupId>log4j</groupId>
               <artifactId>log4j</artifactId>
           </exclusion>
       </exclusions>
   </dependency>
   ```

3. Remove now-unused `<logback.version>` / `<slf4j.version>` properties from the
   consuming project if nothing else references them — the bundle owns those versions.

## Step 4 — Verify

Confirm there is exactly one SLF4J provider (Logback) and no leftover legacy libs:

```bash
mvn -q dependency:tree | grep -iE 'slf4j|logback|commons-logging|log4j'
```

Expected: `slf4j-api`, `logback-classic`, `logback-core`, the three bridges — all
coming via `com.payneteasy:slf4j-stable`, and **no** `commons-logging`, `log4j:log4j`,
or a second SLF4J binding.

Then build and run the app; logging should work with no
"SLF4J: Class path contains multiple SLF4J bindings" warnings.

## Caveats

- **Log4j 2.x apps:** the bundle does not include `log4j-to-slf4j` (the Log4j 2 → SLF4J
  router). If the project genuinely logs through the Log4j 2 API, add
  `org.apache.logging.log4j:log4j-to-slf4j` separately, and exclude `log4j-core`.
- **Conflicting versions:** if another dependency forces an older slf4j/logback, prefer
  the bundle's versions via `dependencyManagement` rather than re-declaring them.
- **Logback config:** this bundle ships the libraries, not a `logback.xml`. Keep the
  consuming project's existing Logback configuration, but check it for two things that
  changed since Logback 1.5.34:
  - Janino conditions (`<if condition="...">`) are no longer evaluated: the whole `<if>`
    block, including `<else>`, is skipped with only a warning, so the appenders and
    loggers inside it are lost. Replace the `condition` attribute with a preceding
    [`<condition>`](https://logback.qos.ch/manual/configuration.html#conditional) element.
  - `SiftingAppender` with the default `MDCBasedDiscriminator` replaces an MDC value with
    `<defaultValue>` if the value is empty, longer than 64 characters, or contains `..`
    or any of `/ \ $ { } [ ] ( ) | ? * + % , @`.
