# New branch - needed adjustments and things to look out for

## POM
In parent POM, adjust Quarkus version, dependencies, or other configuration if needed. E.g.:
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
```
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
Occurences:
- [pom.xml](https://github.com/quarkus-qe/beefy-scenarios/blob/main/pom.xml)
- [005-quarkus-and-maven-profiles/pom.xml](https://github.com/quarkus-qe/beefy-scenarios/blob/main/005-quarkus-and-maven-profiles/pom.xml)
