## Release process
1. Check changes into `master`. Make sure [changelog](CHANGELOG.md) "Unreleased" section is updated
   and [`version`](gradle.properties) has been incremented.
2. Action creates a draft release.
3. Edit draft and publish it as the release.
4. Action builds, tags, and publishes to marketplace, then creates a changelog PR.

## Maintenance
- Bump:
  - [Gradle](gradle/wrapper/gradle-wrapper.properties)
  - [Libraries and plugins](gradle/libs.versions.toml)
  - Action versions for [build](.github/workflows/build.yml) and [release](.github/workflows/release.yml) workflows
- [Platform plugin](https://github.com/JetBrains/intellij-platform-gradle-plugin/releases)
- [Platform versions](https://plugins.jetbrains.com/docs/intellij/build-number-ranges.html#platformVersions)
- [Plugin template](https://github.com/JetBrains/intellij-platform-plugin-template/blob/main/CHANGELOG.md)
