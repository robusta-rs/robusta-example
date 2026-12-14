# Robusta examples

Runnable Java 17 projects showing how to use [Robusta](https://github.com/robusta-rs/robusta)
for formatting and linting.

| Project | Build configuration | Status |
| --- | --- | --- |
| [`gradle-kotlin`](gradle-kotlin/) | Gradle with Kotlin DSL | Ready |
| [`gradle-groovy`](gradle-groovy/) | Gradle with Groovy DSL | Ready |
| [`maven`](maven/) | Maven | Ready |

Each directory is a self-contained project with its own wrapper, build files, Java source, and
`robusta.yaml` configuration.

## Try an example

Choose either Gradle project and run it from its own directory:

```shell
cd gradle-kotlin
./gradlew run
./gradlew robustaCheck
```

Use `gradle-groovy` instead to try the Groovy DSL. The application prints `Hello, world!`, and
`robustaCheck` verifies its formatting and configured lint rules. Run `./gradlew robustaCheckFix`
to apply formatting and safe lint fixes.

Or run the Maven project from its directory:

```shell
cd maven
./mvnw compile exec:java
./mvnw robusta:check
```

`robusta:check` verifies the same formatting and lint rules, and `./mvnw robusta:check-fix`
applies formatting and safe lint fixes.

The Robusta integration is intentionally small. Its relevant files are:

- `build.gradle.kts`, `build.gradle` or `pom.xml`, which applies the Robusta plugin.
- `robusta.yaml`, which configures formatting and lint rules.
- `src/main/java/com/example/App.java`, which provides source for Robusta to check.
