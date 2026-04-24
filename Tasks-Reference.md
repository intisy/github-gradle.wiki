# Tasks Reference

All tasks are in the `github` group and are registered automatically when the plugin is applied.

## `publishGithub`

Creates a GitHub release and uploads JAR asset(s).

**Depends on:** `build`

**Behaviour:**
- Resolves `owner`, `repo`, `version`, `tag`, and `releaseName` from `publishGithub { }` (with auto-detection fallbacks)
- Checks whether a release for the resolved tag already exists; if so, uploads assets to it; otherwise creates a new release
- Uploads the configured artifact(s)

**Run:**
```
gradle publishGithub
```

See [Publishing Releases](Publishing-Releases) for full configuration.

---

## `printGithubDependencies`

Prints all GitHub dependencies declared across all `githubXxx` configurations in all subprojects.

**Run:**
```
gradle printGithubDependencies
```

**Sample output:**
```
[github-gradle] Github Dependency named my-library version 1.0.0 from usermy-org
```

---

## `updateGithubDependencies`

*(Root project only)*

Checks each GitHub dependency for a newer release and updates the version in `build.gradle` automatically.

**Run:**
```
gradle updateGithubDependencies
```

**Behaviour:**
- Queries the GitHub API for the latest release of each dependency
- If a newer version is found, rewrites the version string in `build.gradle` using a text replacement
- Triggers a soft Gradle refresh after all replacements

---

## `generateGithubDependencyMetadata`

*(Internal - runs as part of `processResources`)*

Writes `META-INF/github-dependencies.json` into the build output. This file is embedded in your published JAR and read by downstream consumers to resolve transitive GitHub dependencies.

**Format:**
```json
[
  {"group":"my-org","name":"my-library","version":"1.0.0"}
]
```

---

## `processGitHubResources`

*(Internal - runs before `processResources`)*

Clones or pulls the repository configured in `github { resources { } }` and copies files into the resource source directory.

Only active when `github.resources.repoUrl` is set.
