# New branch - needed adjustments and things to look out for

## POM

In parent POM, adjust Quarkus version, dependencies, build image versions, or other configuration if needed. E.g.:
```xml
...
  <groupId>io.quarkus.qe</groupId>
  <artifactId>beefy-scenarios</artifactId>
...
  <properties>
    ...
    <quarkus.platform.version>1.11.6.Final</quarkus.platform.version>
    <quarkus-plugin.version>1.11.6.Final</quarkus-plugin.version>
    ...
  </properties>
...
```
`005-quarkus-and-maven-profiles/pom.xml` references specific Quarkus version in a profile:
```xml
...
    <parent>
        <groupId>io.quarkus.qe</groupId>
        <artifactId>beefy-scenarios</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>
    <artifactId>005-quarkus-and-maven-profiles</artifactId>
...
    <profiles>
        <profile>
            <id>my-profile</id>
            ...
            <properties>
                <quarkus.platform.version>1.11.5.Final</quarkus.platform.version>
                <quarkus-plugin.version>1.11.5.Final</quarkus-plugin.version>
            </properties>
            ...
        </profile>
    </profiles>
</project>
```
References:
- [pom.xml](https://github.com/quarkus-qe/beefy-scenarios/blob/main/pom.xml)
- [005-quarkus-and-maven-profiles/pom.xml](https://github.com/quarkus-qe/beefy-scenarios/blob/main/005-quarkus-and-maven-profiles/pom.xml)


## Github wokrflows

### Pull Request Build

`quarkus-main-build` job should not be necessary if the branch uses published Quarkus release. Optionally, the job may be removed:
```yaml
name: "Pull Request Build"
on:
  - pull_request
jobs:
# REMOVE
#  quarkus-main-build:
#    name: Quarkus Main build
...
  linux-build:
    name: Linux - PR build
    runs-on: ubuntu-latest
# REMOVE
#    needs: quarkus-main-build
    ...
  windows-build:
    name: Windows - PR build
    runs-on: windows-latest
# REMOVE
#    needs: quarkus-main-build
    ...
```
References:
- [.github/workflows/pr.yaml](https://github.com/quarkus-qe/beefy-scenarios/blob/main/.github/workflows/pr.yaml)


### Daily Build and Quarkus ecosystem CI

Triggered only on default branch.

References:
- [.github/workflows/daily.yaml](https://github.com/quarkus-qe/beefy-scenarios/blob/main/.github/workflows/daily.yaml)
- [.github/workflows/quarkus-snapshot.yaml](https://github.com/quarkus-qe/beefy-scenarios/blob/main/.github/workflows/quarkus-snapshot.yaml)