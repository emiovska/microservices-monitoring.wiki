# Configuration for maven dependency deployment

First add these properties to the pom.xml file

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

Also you need to add the following lines into the pom.xml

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

As a final step you need to add this into the `.m2` folder into the `settings.xml`, if this file does not exist, simply created it.
Add the following info into the `settings.xml` file:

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

As a final step just call `mvn clean deploy` and the project will be deployed to GitHub.