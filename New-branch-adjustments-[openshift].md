# New branch - needed adjustments and things to look out for
## POM

## Github wokrflows (`/.github/workflows/ci.yml`)
### Build of `main` branch or any build using Quarkus `main`
`build-master` job - either remove entirely, or adjust to build appropriate branch of Quarkus. E.g.:
```yaml
...
  build-master:
    name: JVM build - Quarkus 1.11
    runs-on: ubuntu-latest
    strategy:
      matrix:
        java: [ 11 ]
    steps:
      - uses: actions/checkout@v1
      - uses: actions/cache@v1
        with:
          path: ~/.m2/repository
          key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
          restore-keys: |
            ${{ runner.os }}-maven-
      - name: Install JDK {{ matrix.java }}
        # Uses sha for added security since tags can be updated
        uses: joschi/setup-jdk@e87a7cec853d2dd7066adf837fe12bf0f3d45e52
        with:
          java-version: openjdk${{ matrix.java }}
      - name: Build Quarkus 1.11
        run: git clone https://github.com/quarkusio/quarkus.git && cd quarkus && git checkout 1.11 && mvn -B -s .github/mvn-settings.xml clean install -DskipTests -DskipITs -DskipDocs
      - name: Build with Maven
        run: mvn -fae -V -B clean test -Dquarkus-core-only -Dinclude.serverless
      - name: Zip Artifacts
        run: |
          zip -R artifacts-jvm${{ matrix.java }}.zip 'surefire-reports/*'
      - uses: actions/upload-artifact@v1
        with:
          name: ci-artifacts
          path: artifacts-jvm${{ matrix.java }}.zip
...
```
## Kubernetes resources
When referencing a repository, look out for compatibility issues with (un)specified branch. E.g:
```yaml
...
- apiVersion: build.openshift.io/v1
  kind: BuildConfig
  metadata:
    name: quickstart-using-s2i
  spec:
    output:
      to:
        kind: ImageStreamTag
        name: quickstart-using-s2i:latest
    source:
      git:
        uri: https://github.com/quarkusio/quarkus-quickstarts
        ref: "1.11"
      contextDir: "getting-started"
      type: Git
      configMaps:
      - configMap:
          name: settings-mvn
        destinationDir: "/configuration"
    strategy:
      type: Source
      sourceStrategy:
        env:
        - name: MAVEN_ARGS
          value: -s /configuration/settings.xml -Dquarkus-plugin.version=${version.plugin.quarkus} -Dquarkus.platform.version=${version.quarkus} -Dquarkus.platform.group-id=${quarkus.platform.group-id} -Dquarkus.platform.artifact-id=${quarkus.platform.artifact-id} -DskipTests=true
        from:
          # This is the default JDK version when creating the quickstart from OpenShift Console
          kind: ImageStreamTag
          namespace: openshift
          name: 'java:openjdk-11-el7'
    triggers:
    - type: ConfigChange
    - type: ImageChange
      imageChange: {}
...
```