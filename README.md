# nob

Single-file Kotlin build system. `nob` embeds its Kotlin implementation, extracts it to `.nob/nob.kt`, compiles it with installed `kotlinc`, caches runnable bytecode in `.nob/nob.jar`, then runs it with installed `java`. It rebuilds when embedded source or Kotlin compiler version changes. Module compilation uses installed Kotlin compiler daemon (`kotlin-compiler`, `kotlin-daemon`, and `kotlin-daemon-client`) and falls back to `kotlinc` if daemon startup fails.

Requirements: JDK and Kotlin compiler (`kotlinc`) on `PATH`. Override discovery with `JAVA=/path/to/java` or `KOTLINC=/path/to/kotlinc`.

## Use

```sh
./nob build
./nob release app
./nob release_fat app
./nob run app
./nob launch-info app
./nob test-launch-info app
./nob test app
./nob test
./nob clean
```

Modules are discovered recursively from `<module>.nob` files. A config with no properties is valid: its name declares the module, production Kotlin sources and a top-level `main` function are discovered automatically.

`launch-info <module>` performs incremental compilation and atomically writes
`.nob/launch/<module>.json` without creating a release jar or running the app.
The version-1 JSON contains `module`, `workingDirectory`, `java`, `mainClass`,
`classPath`, `classDirectories`, and `sourceRoots`. Paths are absolute;
`classPath` is the runtime classpath, including Kotlin stdlib and normal local
module dependencies but excluding compile-only dependencies. Source roots cover
the selected module and its runtime local-module closure. This export and `run`
share entrypoint, classpath, and JDK resolution, including `main=`/`jdkHome=` and
defaults. Debuggers can launch `java -cp ... MainClass` directly from these values.

`test-launch-info <module>` shares compilation with `test`, but does not execute
tests or replace existing test reports. It writes `.nob/launch/test/<module>.json`
with `kind: "test"`, JUnit ConsoleLauncher as `mainClass`, test/runtime dependencies
and source roots, and launcher `arguments`. A debugger appends explicit JUnit
`--select-method` or `--select-class` selectors after these arguments and starts
the exported Java executable suspended. No application main function is required.

`release [module...]` compiles modules and writes `.nob/out/<module>/<module>.jar` with dependencies in adjacent `runtime-libs/`. Keep both together when distributing. `release_fat [module...]` writes a self-contained `<module>-fat.jar` in the same directory. Both include transitive production dependencies, local modules, and Kotlin stdlib, excluding test dependencies. Omit module names to release all modules.

Run executable releases with `java -jar .nob/out/app/app.jar` or `java -jar .nob/out/app/app-fat.jar`. Main-class discovery follows `run`; library modules without a main function are supported. Fat JARs merge service providers, preserve Kotlin and multi-release metadata, and discard dependency manifests/signatures. Other duplicate entries use the first entry, with the selected module taking precedence.

```properties
# services/api/api.nob defines module "api"
dependency=io.ktor:ktor-server-netty:3.2.2
dependency=org.slf4j:slf4j-simple:2.0.17
```

Source discovery starts at config directory and recognizes conventional layouts including `src/main/kotlin`, module directories, and `src`. It excludes generated directories. Use overrides only for ambiguity:

```properties
sources=custom/kotlin,generated/kotlin
main=com.example.ServerKt
compilerArgs=-jvm-target 21
compilerPlugin=serialization
resources=src/main/resources,assets
testResources=src/test/resources
jvmTarget=21
jdkHome=/path/to/jdk
```

`main` is inferred from exactly one top-level `fun main(...)`; `run` reports candidates when ambiguous. Dependencies use Maven coordinates and resolve transitively from Maven-compatible repositories. Maven version ranges from transitive metadata resolve to the highest matching published version. Gradle `.module` metadata selects JVM variants where published.

Main dependencies use `dependency=`. Test-only dependencies use `testdependency=`. Local modules are declared as dependencies by name and are compiled first:

`compileOnly=` accepts Maven coordinates or `module:<name>`. These dependencies (and their normal transitive dependencies) are available for production and test compilation, but excluded from `run`, test execution, and both release formats. They are not exported to consumers of local modules. Declare a normal `dependency=` or `testdependency=` as well if runtime availability is needed. Compile and runtime classpaths are cached separately; inspect them with `./nob classpath app` and `./nob classpath app --runtime`.

```properties
dependency=module:core
dependency=io.ktor:ktor-server-netty:3.6.0
testdependency=module:test-support
testdependency=org.jetbrains.kotlin:kotlin-test:2.4.20
compileOnly=jakarta.servlet:jakarta.servlet-api:6.1.0
compileOnly=module:provided-api
compileOnly=file:../libraries/paper-api.jar
dependency=file:libs/helper.jar
```

Production source roots are inferred from `src/main/kotlin`, `main`, `src`, and nearby module directories. Test roots are inferred from `src/test/kotlin`, `src/test`, and `test`. Override either with `sources=` or `testSources=`. `./nob test` automatically resolves and runs JUnit Platform Console; no JUnit runner declaration is needed.

Resources are discovered from module-config-relative `src/main/resources` and `src/test/resources`. Override with `resources=` or `testResources=` (comma-separated directories); an empty value disables discovery. Paths within each root become classpath-relative paths. Production resources are available to `run`, tests, and both release formats; test resources are copied only for tests. Resources sync even when Kotlin compilation is cached, and deleted resources are removed using a generated ownership manifest. Duplicate resource paths and collisions with compiler/existing output are rejected. Resource changes do not require Kotlin recompilation.

Run all discovered test-bearing modules with `./nob test`, or one module with `./nob test app`. JUnit Console selectors pass through, for example `./nob test app --select-class com.example.AppTest`.

Test output is written under `.out/<module>/test/`: JUnit XML is in `junit/`, full process output is `console.log`, and `index.html` summarizes failures. Output emitted while an individual test executes is also written to `tests/<test-id>.log` and linked from the report; startup and teardown output remains only in `console.log`.

Resolver is implemented with JDK `HttpClient` and XML APIs only. Artifacts, POMs, and Gradle `.module` metadata cache under `~/.cache/nob/m2`; resolved module classpaths cache under `.nob/classpath` and are invalidated when reachable module configuration or repository settings change. Build outputs are `.nob/out`.

Local dependencies use `file:<path>` in `dependency=`, `compileOnly=`, or `testdependency=`. Paths are relative to the declaring module config and must name an existing JAR or compiled-class directory. Normal local dependencies are included in runtime classpaths and releases; compile-only local dependencies are not. Globs are not supported.

Compilation uses content fingerprints under `.nob/inputs`, not modification times. Inputs include source membership/content, module config, effective compiler options, compiler libraries, JDK release metadata, dependency JARs/directories, compiler plugins, and referenced `@argument-files`. Classpath paths inside argument files are tracked too. Compiler argument paths retain compiler semantics (relative to the invocation directory), unlike config-relative `file:` dependencies. Dependency evaluation happens before cache checks; fingerprints are saved only after successful compilation. Resources sync separately without recompiling Kotlin.
