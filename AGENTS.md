# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Maven extension (an `EventSpy`) that records build timings, plus a small standalone HTTP server/UI that displays them. Both ship in one fat jar (`maven-build-scanner-jar-with-dependencies.jar`). Java 8 source/target (`java.version` in `pom.xml`); CI runs on Java 8, 11 and 16.

## Commands

```bash
mvn test                                  # run tests (what CI runs: mvn test --batch-mode --no-snapshot-updates)
mvn test -Dtest=LifecycleProfilerTest     # single test class
mvn test -Dtest=LifecycleProfilerTest#methodName   # single test method
mvn package                               # build target/maven-build-scanner-jar-with-dependencies.jar
java -jar target/maven-build-scanner-jar-with-dependencies.jar   # start the UI server on http://localhost:3000
```

- Spotless (google-java-format, remove unused imports) is bound to the `compile` phase with the `apply` goal, so any build **reformats sources in place**. Expect diffs after building.
- To try the extension locally on any Maven project: `mvn package`, then copy the jar into `$(mvn help:evaluate -Dexpression=maven.home -DforceStdout -q)/lib/ext/` (or list it in that project's `.mvn/extensions.xml`), run a build there, then start the server.
- Docker: `docker-compose up -d` runs the server on port 3000 (Dockerfile just runs the jar; it mounts `~/.mvn`).

## Architecture

Two independent halves communicate only through files on disk:

1. **Extension side** — `LifecycleProfiler` (`@Named @Singleton`, discovered via the `sisu-maven-plugin` `main-index` goal, which generates the Sisu index at build time). It handles Maven `ExecutionEvent`s (SessionStarted/Ended, ProjectStarted/Succeeded/Failed, MojoStarted/Succeeded/Failed), building up a `SessionProfile` → `ProjectProfile` → `MojoProfile` tree in `model/`. It writes through the `DataWriter` interface (`DiskDataWriter` by default; tests inject their own via the package-private constructor). It checkpoints periodically during the build and does a final write on SessionEnded. `onEvent` is `synchronized` because Maven may fire events from parallel (`-T`) build threads; mojos record a per-thread index for the timeline.
2. **Server side** — `Server` (main class of the jar, uses the JDK built-in `com.sun.net.httpserver`) serves the single-page `src/main/resources/index.html` and a JSON API under `/api/v1/` (`project-summaries`, `session-summaries/<groupId:artifactId>`, `session-profiles/<id>`), reading through `DiskDataStorage`.

`infra/DiskDataStorage` is the shared persistence layer used by both halves; data lives under `~/.mvn/scans`. The `*Summary` model classes are lightweight index records (for listing); `SessionProfile` is the full detail record.

Note: the extension is loaded inside Maven's classloader, so runtime dependencies (jackson, commons-io) are bundled in the jar, while `maven-core` and lombok are `provided`. Model classes use Lombok.
