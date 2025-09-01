# Problematic download from transitive repository

Minimal setup to produce a download from a transitive repository (even if `-itr`) is used.


### Preparation

```
mvn install
cd child2
```

### Problematic download in module _child2_

```
$ mvn -itr cyclonedx:2.9.0:makeBom -U
[INFO] Scanning for projects...
[INFO]
[INFO] ----------------------------< test:child2 >-----------------------------
[INFO] Building child2 0.0.1-SNAPSHOT
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO]
[INFO] --- cyclonedx:2.9.0:makeBom (default-cli) @ child2 ---
[INFO] CycloneDX: Resolving Dependencies
[WARNING] Could not transfer metadata test:child1:0.0.1-SNAPSHOT/maven-metadata.xml from/to maven-default-http-blocker (http://0.0.0.0/): Blocked mirror for repositories: [apache.snapshots (http://repository.apache.org/snapshots, default, snapshots)]
[WARNING] Could not transfer metadata test:wrong-repo-parent:0.0.1-SNAPSHOT/maven-metadata.xml from/to maven-default-http-blocker (http://0.0.0.0/): Blocked mirror for repositories: [apache.snapshots (http://repository.apache.org/snapshots, default, snapshots)]
[WARNING] test:wrong-repo-parent:0.0.1-SNAPSHOT/maven-metadata.xml failed to transfer from http://0.0.0.0/ during a previous attempt. This failure was cached in the local repository and resolution will not be reattempted until the update interval of maven-default-http-blocker has elapsed or updates are forced. Original error: Could not transfer metadata test:wrong-repo-parent:0.0.1-SNAPSHOT/maven-metadata.xml from/to maven-default-http-blocker (http://0.0.0.0/): Blocked mirror for repositories: [apache.snapshots (http://repository.apache.org/snapshots, default, snapshots)]
[INFO] CycloneDX: Creating BOM version 1.6 with 2 component(s)
[INFO] CycloneDX: Writing and validating BOM (JSON): C:\Users\magu\eclipse-workspace-okular-bis\wrong-repo\child2\target\bom.json
[WARNING] Unknown keyword meta:enum - you should define your own Meta Schema. If the keyword is irrelevant for validation, just use a NonValidationKeyword or if it should generate annotations AnnotationKeyword
[WARNING] Unknown keyword deprecated - you should define your own Meta Schema. If the keyword is irrelevant for validation, just use a NonValidationKeyword or if it should generate annotations AnnotationKeyword
[INFO]            attaching as child2-0.0.1-SNAPSHOT-cyclonedx.json
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  1.379 s
[INFO] Finished at: 2025-08-14T16:21:00+02:00
[INFO] ------------------------------------------------------------------------
```

Maven shouldn't have tried to download from _apache.snapshots_.

### All in one

```
mvn -q install && cd child2 && mvn -itr cyclonedx:makeBom -U && cd ..
```