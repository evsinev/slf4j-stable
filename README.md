# SLF4J Stable

A drop-in logging bundle that provides a stable, consistent logging setup based on
[SLF4J](https://www.slf4j.org/) with [Logback](https://logback.qos.ch/) as the implementation.
Adding a single dependency pulls in the SLF4J API, Logback, and bridges for the legacy
logging frameworks — all pinned to versions that are known to work together.

## Versions

| Component | Version |
|-----------|---------|
| SLF4J     | 2.0.18  |
| Logback   | 1.5.34  |

These are the only two version numbers in the whole bundle. Every SLF4J module
(API and bridges) shares the SLF4J version, and every Logback module shares the
Logback version — see [Dependencies](#dependencies).

## Features

- Preconfigured SLF4J API with Logback as the backend.
- Bundled bridges that route legacy logging frameworks into SLF4J:
  - **jcl-over-slf4j** — Jakarta Commons Logging → SLF4J
  - **log4j-over-slf4j** — Log4j → SLF4J
  - **jul-to-slf4j** — `java.util.logging` → SLF4J
- Built for **Java 21**.

## Usage

Add the dependency to your Maven project:

```xml
<dependency>
    <groupId>com.payneteasy</groupId>
    <artifactId>slf4j-stable</artifactId>
    <version>1.0-7</version>
</dependency>
```

And register the PaynetEasy Maven repository:

```xml
<repository>
    <id>pne</id>
    <name>payneteasy repo</name>
    <url>https://maven.pne.io</url>
</repository>
```

> **Migrating an existing project?** See [INTEGRATION.md](INTEGRATION.md) for a
> step-by-step guide on replacing direct SLF4J/Logback dependencies with this bundle —
> it's written to be followed by Claude Code or by hand.

## Dependencies

Brought in transitively by `slf4j-stable`:

| Module                          | Group              | Version |
|---------------------------------|--------------------|---------|
| slf4j-api                       | org.slf4j          | SLF4J   |
| jcl-over-slf4j                  | org.slf4j          | SLF4J   |
| log4j-over-slf4j                | org.slf4j          | SLF4J   |
| jul-to-slf4j                    | org.slf4j          | SLF4J   |
| logback-classic                 | ch.qos.logback     | Logback |
| logback-core                    | ch.qos.logback     | Logback |

The **SLF4J** and **Logback** columns refer to the version numbers listed in
[Versions](#versions).

## Requirements

- Java 21 or higher
