# Configuration for maven dependency deployment

This deployment method is using the github [site-maven-plugin](https://github.com/github/maven-plugins#readme) to push your artifacts to github and does not require you to learn new maven commands because it ties down to the standard maven deploy command `mvn deploy`. Note that with this method you can deploy only to your repository unless someone gives you a username and a password/token to authenticate to the repository you want to deploy.

First, for better future configuration, add this lines into the `<properties>` tag in your `pom.xml`.
```
<properties>
     <maven.deploy.plugin.version>2.8.1</maven.deploy.plugin.version>
     <github.site.maven.plugin.version>0.12</github.site.maven.plugin.version>
     <github.deployment.message>[no-issue] Maven artifacts for ${project.name}:${project.version}</github.deployment.message>
     <github.global.server>github</github.global.server>
     <github.repository.branch>YOUR_BRANCH_NAME</github.repository.branch>
     <github.repository.name>YOUR_REPOSITORY_NAME</github.repository.name>
     <github.repository.owner>YOUR_USERNAME</github.repository.owner>
</properties>
```

Then you need to add this lines into your `pom.xml`. Whit this lines you are telling to maven to deploy artifacts to a temporary staging location inside your target directory.

```
<distributionManagement>
     <repository>
          <id>internal.repo</id>
          <name>Temporary Staging Repository</name>
          <url>file://${project.build.directory}/${github.repository.branch}</url>
     </repository>
</distributionManagement>
```

```
<build>
     <plugins>
          <plugin>
               <artifactId>maven-deploy-plugin</artifactId>
               <version>${maven.deploy.plugin.version}</version>
               <configuration>
                    <altDeploymentRepository>
                         internal.repo::default::file://${project.build.directory}/${github.repository.branch}
                    </altDeploymentRepository>
               </configuration>
          </plugin>
     </plugins>
</build>
```

You can test the configuration so far by executing `mvn clean deploy`. The deployed project should be located in  `target/${github.repository.branch}`.

Next you need to add the following lines to the `pom.xml` to configure the `site-maven-plugin` so the uploading to GitHub can work.

```
<build>
     <plugins>
          <plugin>
               <groupId>com.github.github</groupId>
               <artifactId>site-maven-plugin</artifactId>
               <version>${github.site.maven.plugin.version}</version>
               <configuration>
                    <merge>true</merge>
                    <noJekyll>true</noJekyll>
                    <message>${github.deployment.message}</message>
                    <outputDirectory>${project.build.directory}/${github.repository.branch}</outputDirectory>
                    <branch>refs/heads/${github.repository.branch}</branch>
                    <includes>
                         <include>**/*</include>
                    </includes>
                    <repositoryName>${github.repository.name}</repositoryName>
                    <repositoryOwner>${github.repository.owner}</repositoryOwner>
               </configuration>
               <executions>
                    <execution>
                         <goals>
                              <goal>site</goal>
                         </goals>
                         <phase>deploy</phase>
                    </execution>
               </executions>
          </plugin>
     </plugins>
</build>
```

As a final step you need to add the authentication info into the `~/.m2/settings.xml`. If this file does not exist, simply created it.
Add the following xml structure into the `settings.xml` file:

```
<settings>
    <servers>
        <server>
            <id>github</id>
            <username>YOUR_USERNAME</username>
            <password>YOUR_PASSWORD</password>
        </server>
    </servers>
</settings>
```

_**Attention:**_ the server id (github) must be equal with the server id provided in the `<properties>` tag with the name `github.global.server`!

As a final step just call `mvn clean deploy` and the project will be deployed to your GitHub repository, configured in the `<properties>` tag.

**_Note:_** If you are getting an error message `Error creating commit: Invalid request. For 'properties/name', nil is not a string.` you need to provide a `Name` to your GitHub account (In the [settings](https://github.com/settings/profile) view, populate the Name field).

When using the deployed dependencies, you need to add the following lines into the project's `pom.xml`

```
<repositories>
     <repository>
          <id>GitHub repository</id>
          <url>https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME/raw/YOUR_BRANCH_NAME</url>
     </repository>
</repositories>
```