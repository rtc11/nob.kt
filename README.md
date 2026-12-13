# nob

Single-file Kotlin build tool. Bootstraps itself, resolves dependencies, and compiles incrementally using the Kotlin daemon.

## Requirements

JDK, `kotlinc`, and `curl` on `PATH`. Tested with Kotlin **2.5.0**.
First bootstrap downloads the matching Build Tools API JAR into `.nob/`.
Override executables with `JAVA` and `KOTLINC`.

## Quick start

Copy `nob` into your project, then:

```sh
chmod +x nob
touch app.nob
mkdir -p src
echo 'fun main() { println("Hello") }' > src/Main.kt
./nob run app
```

Each `<name>.nob` file defines a module. Empty configs work; sources and main class are discovered automatically.

## Commands

```sh
./nob build                 # build all modules
./nob run app [args...]     # build and run
./nob test [app]            # run JUnit tests
./nob release app           # JAR with adjacent runtime-libs/
./nob release_fat app       # self-contained JAR
./nob classpath app [--runtime]
./nob launch-info app       # export debugger launch JSON
./nob test-launch-info app  # export test launch JSON
./nob clean                 # remove build output and incremental caches
```

Releases: `.nob/out/<module>/`. Test reports: `.out/<module>/test/index.html`.

## Configuration

Paths are relative to the `.nob` file. Repeat dependency keys as needed.

```properties
# app.nob
dependency=io.ktor:ktor-server-netty:3.2.2
dependency=module:core
dependency=file:libs/helper.jar
testdependency=org.junit.jupiter:junit-jupiter-api:5.12.2
compileOnly=jakarta.servlet:jakarta.servlet-api:6.1.0
jvmTarget=21
```

`dependency` is available at compile and runtime; `testdependency` is test-only; `compileOnly` is excluded from runtime and releases.

Optional overrides:

```properties
sources=src/main/kotlin
testSources=src/test/kotlin
main=com.example.MainKt
resources=src/main/resources
testResources=src/test/resources
repository=https://repo.maven.apache.org/maven2
jdkHome=/path/to/jdk
compilerPlugin=serialization
compilerArg=-Werror
```

Conventional source and resource directories are discovered automatically. Default JVM target: `1.8`.

## Compilation

Unchanged modules skip compilation. Source edits compile incrementally; dependency, compiler, JDK, or config changes trigger full rebuilds. Daemon/API failures fall back to `kotlinc`.

Use `NOB_IC_DEBUG=1 ./nob build` for incremental build reports, or `compilerArg=-Xreport-perf` for compiler timings.
