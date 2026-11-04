# Maven Empty Project

Minimalistic project with Maven as its build tool.

## Deploying to Maven Central
```sh
mvn -Pcentral-publisher clean deploy
```

- **Note:** Maven GPG plugin has to know the passphrase for the private GPG key (see https://maven.apache.org/plugins/maven-gpg-plugin/usage.html).
