# Nexus Repository Manager Practical Task

This README documents the complete practical implementation for installing and configuring **Sonatype Nexus Repository Manager**, configuring **Maven** and **Gradle** to use Nexus, publishing the **Spring Petclinic** artifact to Nexus, and verifying the uploaded artifact.

---

## Table of Contents

1. [Task Objectives](#task-objectives)
2. [Prerequisites](#prerequisites)
3. [Install Nexus Repository Manager](#install-nexus-repository-manager)
4. [Configure Admin User](#configure-admin-user)
5. [Configure Maven Repository Proxy](#configure-maven-repository-proxy)
6. [Configure Maven `settings.xml`](#configure-maven-settingsxml)
7. [Configure Gradle to Use Nexus](#configure-gradle-to-use-nexus)
8. [Configure Maven Deployment for Spring Petclinic](#configure-maven-deployment-for-spring-petclinic)
9. [Build Spring Petclinic Using Maven](#build-spring-petclinic-using-maven)
10. [Upload Artifact to Nexus Using Maven](#upload-artifact-to-nexus-using-maven)
11. [Upload Artifact to Nexus Using Gradle](#upload-artifact-to-nexus-using-gradle)
12. [Search and Verify Artifact in Nexus](#search-and-verify-artifact-in-nexus)
13. [Challenges Encountered](#challenges-encountered)
14. [Conclusion](#conclusion)

---

## Task Objectives

The practical task covers the following requirements:

- Install Nexus Repository Manager.
- Configure the Nexus admin user.
- Configure a proxy repository.
- Configure Maven to use Nexus as a mirror.
- Configure Gradle to use Nexus as a dependency repository.
- Upload the Spring Petclinic artifact to Nexus.
- Use Maven deploy plugin configuration in `pom.xml`.
- Define a Gradle artifact publishing task.
- Search and verify uploaded artifacts in Nexus.

---

## Prerequisites

Before starting, make sure the following tools are installed:

- Docker
- Java 17
- Maven or Maven Wrapper
- Gradle or Gradle Wrapper
- Git
- Spring Petclinic project

You can verify Java installation using:

```bash
java -version
```

Expected Java version:

```bash
17.x
```

---

## Install Nexus Repository Manager

Nexus Repository Manager was installed and started using Docker.

### Docker Command

```bash
docker run -d \
  --name nexus \
  -p 8081:8081 \
  sonatype/nexus3
```

### Verify Running Container

```bash
docker ps
```

You should see a running container with the name:

```text
nexus
```

### Access Nexus UI

Open the following URL in your browser:

```text
http://localhost:8081
```

If the UI opens successfully, Nexus has been installed and started correctly.

---

## Configure Admin User

After Nexus starts, retrieve the initial admin password from the container.

### Open Nexus Container Shell

```bash
docker exec -it nexus sh
```

### Read Initial Admin Password

```bash
cat /nexus-data/admin.password
```

Use the displayed password to log in with the default username:

```text
admin
```

After login:

1. Change the default admin password.
2. Complete the initial Nexus setup wizard.
3. Enable anonymous access only if required for your use case.

> **Important:** Do not commit real Nexus passwords into Git. Use environment variables or local-only configuration files.

---

## Configure Maven Repository Proxy

Nexus provides default Maven repositories after installation.

Common default repositories include:

| Repository | Type | Purpose |
|---|---|---|
| `maven-central` | Proxy | Caches dependencies from Maven Central |
| `maven-releases` | Hosted | Stores release artifacts |
| `maven-snapshots` | Hosted | Stores snapshot artifacts |
| `maven-public` | Group | Combines Maven repositories into one public URL |

For this practical task, the following repository was used for dependency caching:

```text
http://localhost:8081/repository/maven-public/
```

This allows Maven and Gradle to download dependencies through Nexus instead of directly accessing Maven Central.

---

## Configure Maven `settings.xml`

A Maven `settings.xml` file was created to configure Nexus as a mirror repository.

### File Location

```bash
~/.m2/settings.xml
```

### Maven Settings Configuration

```xml
<settings>
    <mirrors>
        <mirror>
            <id>nexus</id>
            <mirrorOf>*</mirrorOf>
            <url>http://localhost:8081/repository/maven-public/</url>
        </mirror>
    </mirrors>

    <servers>
        <server>
            <id>nexus</id>
            <username>admin</username>
            <password>YOUR_NEXUS_PASSWORD</password>
        </server>
    </servers>
</settings>
```

### Purpose

This configuration:

- Redirects all Maven dependency downloads through Nexus.
- Uses Nexus as a mirror for Maven Central.
- Provides authentication credentials for artifact deployment.

> Replace `YOUR_NEXUS_PASSWORD` with your actual Nexus password locally. Do not push this file to GitHub.

---

## Configure Gradle to Use Nexus

The Spring Petclinic project already contained Gradle wrapper files:

```text
build.gradle
gradlew
gradlew.bat
settings.gradle
```

### Existing Project Files

```bash
ls
```

Example output:

```text
Dockerfile.basic
Dockerfile.multi
LICENSE.txt
README.md
build.gradle
docker-compose.yml
gradle
gradlew
gradlew.bat
k8s
mvnw
mvnw.cmd
pom.xml
settings.gradle
src
target
```

---

## Gradle Build Configuration

The Spring Petclinic `build.gradle` file uses Java, Spring Boot, dependency management, Checkstyle, GraalVM, CycloneDX, and other plugins.

### Add Maven Publish Plugin

Add the `maven-publish` plugin inside the `plugins` block:

```gradle
plugins {
    id 'java'
    id 'checkstyle'
    id 'org.springframework.boot' version '4.0.3'
    id 'io.spring.dependency-management' version '1.1.7'
    id 'org.graalvm.buildtools.native' version '0.11.5'
    id 'org.cyclonedx.bom' version '3.2.0'
    id 'io.spring.javaformat' version '0.0.47'
    id 'io.spring.nohttp' version '0.0.11'
    id 'maven-publish'
}
```

---

## Configure Nexus Proxy Repository in Gradle

Update the `repositories` block in `build.gradle` to use Nexus.

```gradle
repositories {
    maven {
        url "http://localhost:8081/repository/maven-public/"
        allowInsecureProtocol = true
    }
}
```

### Purpose

This configuration ensures that Gradle downloads dependencies through Nexus instead of directly downloading from Maven Central.

---

## Configure Gradle Artifact Publishing

Add the following `publishing` block to `build.gradle`:

```gradle
publishing {
    publications {
        mavenJava(MavenPublication) {
            from components.java
        }
    }

    repositories {
        maven {
            url = uri("http://localhost:8081/repository/maven-snapshots/")
            allowInsecureProtocol = true

            credentials {
                username = "admin"
                password = "YOUR_NEXUS_PASSWORD"
            }
        }
    }
}
```

> Replace `YOUR_NEXUS_PASSWORD` with your actual Nexus password locally.

---

## Verify Gradle Publish Tasks

Run the following command:

```bash
./gradlew tasks --all | grep publish
```

Expected output:

```text
publish - Publishes all publications produced by this project.
publishAllPublicationsToMavenRepository - Publishes all Maven publications produced by this project to the maven repository.
publishMavenJavaPublicationToMavenLocal - Publishes Maven publication 'mavenJava' to the local Maven repository.
publishMavenJavaPublicationToMavenRepository - Publishes Maven publication 'mavenJava' to Maven repository 'maven'.
publishToMavenLocal - Publishes all Maven publications produced by this project to the local Maven cache.
```

---

## Configure Maven Deployment for Spring Petclinic

The Spring Petclinic project's `pom.xml` file was updated with `distributionManagement`.

Because the application version was:

```xml
<version>4.0.0-SNAPSHOT</version>
```

the deployment target must be the Nexus snapshot repository.

### Add Distribution Management in `pom.xml`

```xml
<distributionManagement>
    <snapshotRepository>
        <id>nexus</id>
        <name>Nexus Snapshots</name>
        <url>http://localhost:8081/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

### Why Snapshot Repository?

Since the project version is:

```text
4.0.0-SNAPSHOT
```

the artifact must be deployed to:

```text
maven-snapshots
```

not:

```text
maven-releases
```

---

## Build Spring Petclinic Using Maven

Use the Maven wrapper to build the project.

```bash
./mvnw clean package -DskipTests
```

### Result

The application was compiled successfully and the JAR artifact was generated.

Expected artifact path:

```text
target/spring-petclinic-4.0.0-SNAPSHOT.jar
```

Example successful Maven output:

```text
[INFO] Building petclinic 4.0.0-SNAPSHOT
[INFO] BUILD SUCCESS
```

---

## Upload Artifact to Nexus Using Maven

Deploy the generated artifact to Nexus using Maven.

```bash
./mvnw clean deploy -DskipTests
```

### Deployment Target

```text
http://localhost:8081/repository/maven-snapshots/
```

### Result

The artifact was uploaded successfully to Nexus.

Maven automatically generated metadata files during deployment.

---

## Upload Artifact to Nexus Using Gradle

First, verify the Gradle installation using the Gradle wrapper:

```bash
./gradlew --version
```

Example output:

```text
Gradle 9.2.1
Kotlin: 2.2.20
Groovy: 4.0.28
Launcher JVM: 17.0.18
OS: Mac OS X aarch64
```

### Publish Artifact

Run:

```bash
./gradlew publish -x test
```

This command publishes the Gradle artifact to the Nexus repository configured in the `publishing` block.

---

## Search and Verify Artifact in Nexus

Artifact verification was performed using the Nexus Browse functionality.

### Steps

1. Open Nexus UI:

```text
http://localhost:8081
```

2. Log in as admin.
3. Go to:

```text
Browse
```

4. Select:

```text
maven-snapshots
```

5. Navigate to the artifact path:

```text
maven-snapshots
└── org
    └── springframework
        └── samples
            └── spring-petclinic
                └── 4.0.0-SNAPSHOT
```

### Uploaded Files

The following files were verified in Nexus:

```text
spring-petclinic-4.0.0-SNAPSHOT.jar
spring-petclinic-4.0.0-SNAPSHOT.pom
maven-metadata.xml
```

---

## Challenges Encountered

### Issue: Deployment Failed to `maven-releases`

Error:

```text
Repository version policy: RELEASE does not allow version 4.0.0-SNAPSHOT
```

### Reason

The project version was a snapshot version:

```text
4.0.0-SNAPSHOT
```

Snapshot versions cannot be deployed to a release repository.

### Resolution

The deployment repository was changed from:

```text
maven-releases
```

to:

```text
maven-snapshots
```

Updated `pom.xml` configuration:

```xml
<distributionManagement>
    <snapshotRepository>
        <id>nexus</id>
        <name>Nexus Snapshots</name>
        <url>http://localhost:8081/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

---

## Useful Commands Summary

### Start Nexus

```bash
docker run -d \
  --name nexus \
  -p 8081:8081 \
  sonatype/nexus3
```

### Check Running Containers

```bash
docker ps
```

### Get Nexus Admin Password

```bash
docker exec -it nexus sh
cat /nexus-data/admin.password
```

### Build Maven Project

```bash
./mvnw clean package -DskipTests
```

### Deploy Maven Artifact

```bash
./mvnw clean deploy -DskipTests
```

### Check Gradle Version

```bash
./gradlew --version
```

### List Gradle Publish Tasks

```bash
./gradlew tasks --all | grep publish
```

### Publish Using Gradle

```bash
./gradlew publish -x test
```

---

## Security Notes

Do not commit the following files or values to Git:

```text
~/.m2/settings.xml
Nexus admin password
.env files
hardcoded credentials
```

Recommended approach:

- Use environment variables.
- Use local-only configuration files.
- Add sensitive files to `.gitignore`.
- Mask passwords in documentation.

Example `.gitignore` entries:

```gitignore
.env
*.env
settings.xml
```

---

## Conclusion

Sonatype Nexus Repository Manager was successfully installed and configured using Docker.

Maven was configured to use Nexus as a mirror repository through `settings.xml`.

Gradle was configured to use Nexus for dependency resolution and artifact publishing.

The Spring Petclinic project was built successfully, and the generated artifact was deployed to the Nexus `maven-snapshots` repository.

The uploaded artifact was verified successfully through the Nexus Browse interface.

This practical task demonstrates centralized dependency management, artifact publishing, and repository verification using Nexus Repository Manager.
