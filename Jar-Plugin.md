## Example:

### Optional parameter: forceCreation

> Require the jar plugin to build a new JAR even if none of the contents appear to have changed.

### How to use `forceCreation` parameter:
```
$ mvn jar:jar -Djar.finalName=JarStiw3054 -Djar.forceCreation=true
```

### How to include in pom.xml file:

```xml
<build>
    <pluginManagement>
        <plugins>
            <plugin>
                <artifactId>maven-jar-plugin</artifactId>
                <version>2.4</version>
                <configuration>
                    <finalName>JarStiw3054</finalName>
                    <forceCreation>true</forceCreation>
                    <excludes>**/UcpApp.class</excludes>
                </configuration>
            </plugin>
        </plugins>
    </pluginManagement>
</build>
```

### References:

1. https://maven.apache.org/plugins/index.html
2. https://maven.apache.org/plugin-tools/maven-plugin-plugin/plugin-info.html
3. https://maven.apache.org/plugins/maven-clean-plugin/
4. https://maven.apache.org/plugins/maven-clean-plugin/clean-mojo.html
5. https://maven.apache.org/plugins/maven-jar-plugin/
6. https://maven.apache.org/plugins/maven-jar-plugin/jar-mojo.html
7. https://maven.apache.org/plugins/maven-jar-plugin/test-jar-mojo.html
8. https://maven.apache.org/guides/mini/guide-configuring-plugins.html