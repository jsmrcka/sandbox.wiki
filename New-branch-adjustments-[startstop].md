# New branch - needed adjustments and things to look out for

## POM

In parent POM, adjust Quarkus version:
```xml
...
    <groupId>io.quarkus.ts.startstop</groupId>
    <artifactId>parent</artifactId>
...
    <properties>
        <quarkus.version>1.13.3.Final</quarkus.version>
        ...
    </properties>
...
```
References:
- [pom.xml](https://github.com/quarkus-qe/quarkus-startstop/blob/main/pom.xml)