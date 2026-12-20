# Hacking

## Build

    mvn verify

Maven itself needs JDK 21 or later (for Checkstyle). The library is compiled for Java 8
(`maven.compiler.release=8`). To run the tests on another JDK:

    mvn verify -Dtest.jvm=/path/to/jdk8/bin/java

CI runs the tests on JDK 8, 11, 17, 21 and 25.

## Release Flow

Releases are driven by [tagpr](https://github.com/Songmu/tagpr) with the default `GITHUB_TOKEN`.

1. Every push to `master` makes tagpr open or update a release PR that bumps the version
   (tags are plain versions such as `0.1.1`, no `v` prefix) and updates `CHANGELOG.md`.
   Add the `tagpr:minor` or `tagpr:major` label to it for a bigger bump.
2. Merging the release PR makes tagpr push the tag and call `.github/workflows/release.yml`,
   which sets the version from the tag, signs the artifacts, publishes them to Maven Central
   through the Central Portal (`mvn deploy -Prelease`) and then creates the GitHub release.
3. If publishing fails, fix the cause and run the Release workflow by hand
   (Actions → Release → Run workflow) with the same tag.

The workflow needs these repository secrets:

| Secret | Value |
| ------ | ----- |
| `MAVEN_CENTRAL_USERNAME` | Central Portal user token (username part) |
| `MAVEN_CENTRAL_PASSWORD` | Central Portal user token (password part) |
| `GPG_PRIVATE_KEY` | ASCII-armored signing key (`gpg --export-secret-keys --armor <key id>`) |
| `GPG_PASSWORD` | Passphrase of the signing key |
