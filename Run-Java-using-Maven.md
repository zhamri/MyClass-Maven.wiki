
## For Mac:

```
$ mvn compile
$ mvn exec:java -Dexec.mainClass="com.example.Main"
$ mvn exec:java -Dexec.mainClass="com.example.Main" -Dexec.args="arg0 arg1"
$ mvn exec:java -Dexec.mainClass="com.example.Main" -Dexec.classpathScope=runtime
```

## For Windows:

*Apply quotes for exec.mainClass and exec.args*

```
$ mvn compile
$ mvn exec:java -D"exec.mainClass"="com.example.Main"
```

## Plugin:

```xml
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>exec-maven-plugin</artifactId>
    <version>1.6.0</version>
    <executions>
        <execution>
            <goals>
                <goal>java</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <mainClass>com.example.Main</mainClass>
        <arguments>
            <argument>arg0</argument>
            <argument>arg1</argument>
        </arguments>
    </configuration>
</plugin>
```

### Advanced options:

```
$ mvn exec:help -Ddetail=true -Dgoal=java  
```

### References:
1. https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/Maven_SE/Maven.html
2. https://stackoverflow.com/questions/9846046/run-main-class-of-maven-project
3. http://www.mojohaus.org/exec-maven-plugin/usage.html
4. http://www.vineetmanohar.com/2009/11/3-ways-to-run-java-main-from-maven/