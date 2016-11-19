## Pre-requisite

Open your Maven settings (~/.m2/settings.xml) and add the following server configuration:

```xml
<server>
    <id>github</id>
    <username>YOUR_GITHUB_USERNAME</username>
    <password>YOUR_PASSWORD</password>
</server>
```

## Command

```sh
mvn clean post-site -Pdeploy-site
```