# attest-spring-common-version-check

Gradle script that checks whether a consumer build uses the latest `attest-spring-common` version.

## Usage

Add to the consumer `build.gradle`:

```groovy
apply from: 'https://raw.githubusercontent.com/Attest/attest-spring-common-version-check/main/version-check.gradle'
```

Requires a GitHub token with package read access to look up the latest published version.
