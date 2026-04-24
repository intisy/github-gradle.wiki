# Getting Started

## Requirements

- Gradle 7.x or 8.x (Java 8 source compatibility)
- A GitHub Personal Access Token for private repositories (public repos work unauthenticated for downloads, but a token is needed to publish)

## Apply the plugin

**plugins DSL (recommended):**

```groovy
plugins {
    id "java"
    id "io.github.intisy.github-gradle" version "1.3.8"
}
```

**Legacy buildscript:**

```groovy
buildscript {
    repositories {
        maven { url "https://plugins.gradle.org/m2/" }
    }
    dependencies {
        classpath "io.github.intisy:github-gradle:1.3.8"
    }
}
apply plugin: "io.github.intisy.github-gradle"
```

## Minimal consumer setup

```groovy
plugins {
    id "java"
    id "io.github.intisy.github-gradle" version "1.3.8"
}

github {
    accessToken = "ghp_YOUR_TOKEN_HERE"
}

dependencies {
    githubImplementation "my-org:my-library:1.0.0"
}
```

## Minimal publisher setup

```groovy
plugins {
    id "java"
    id "io.github.intisy.github-gradle" version "1.3.8"
}

version = "1.0.0"

github {
    accessToken = "ghp_YOUR_TOKEN_HERE"
}
```

Then run:

```
gradle publishGithub
```

The plugin auto-detects `owner` and `repo` from your git remote origin, uses `project.version` as the version, and selects the first suitable JAR from `build/libs/`.

See [Token Setup](Token-Setup) for how to create a token.
