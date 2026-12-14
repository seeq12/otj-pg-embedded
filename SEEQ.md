# Seeq's build of otj-pg-embedded

This fork is published as `com.opentable.components:otj-pg-embedded:<upstream version>-SEEQ<n>`, with `<n>` counting
the Seeq releases of that upstream version. It adds `Builder.customizeContainer` to upstream, which customizes the
Testcontainers container before it starts, for anything the builder has no setting for.

## Moving to a new upstream release

Branch `seeq/<version>` from the upstream tag `otj-pg-embedded-<version>`, cherry-pick the Seeq commits of the previous
`seeq/` branch and set the version in `pom.xml` to `<version>-SEEQ1`.

## Publishing

Build and test it (this needs Docker), then upload it to the `maven-releases` repository:

```bash
mvn verify
sq secret exec NEXUS_USERNAME,NEXUS_PASSWORD -c 'mvn -s .mvn/seeq-nexus-settings.xml deploy:deploy-file \
    -DrepositoryId=seeq-nexus -Durl=https://nexus.seeq-labs.com/repository/maven-releases \
    -DpomFile=pom.xml -Dfile=target/otj-pg-embedded-1.1.3-SEEQ2.jar \
    -Dsources=target/otj-pg-embedded-1.1.3-SEEQ2-sources.jar'
```

Plain `mvn deploy` would publish to Maven Central instead, as upstream's release does.
