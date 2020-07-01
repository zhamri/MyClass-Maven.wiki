## How to generate JavaDoc:

### Example:
```
$ mvn javadoc:javadoc  
$ mvn javadoc:javadoc -Dheader=MyHeader -Dfooter=MyFooter  
```

----
### Dependency Information:

Example:
```xml
<dependency>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-javadoc-plugin</artifactId>
    <version>3.1.0</version>
    <type>maven-plugin</type>
</dependency>
```

### Maven JavaDoc plugin:

Example:
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-javadoc-plugin</artifactId>
            <version>3.1.0</version>
            <configuration>
                <source>1.8</source>
                <target>1.8</target>
            </configuration>
            <tags>
            ...
            </tags>
        </plugin>
    </plugins>
</build>
```

### JavaDoc Comments:

```
// This is a single line comment
 
/*
 * This is a regular multi-line comment
 */
 
/**
 * This is a Javadoc
 */
```

### Code Example:

1. https://github.com/eugenp/tutorials/blob/master/core-java/src/main/java/com/baeldung/javadoc/SuperHero.java

### References:
1. https://maven.apache.org/plugins/maven-javadoc-plugin/
1. https://maven.apache.org/plugins/maven-javadoc-plugin/usage.html
1. https://maven.apache.org/plugins/maven-javadoc-plugin/javadoc-mojo.html
1. https://maven.apache.org/plugins/maven-javadoc-plugin/dependency-info.html
1. https://www.baeldung.com/javadoc
1. https://www.mkyong.com/maven/generate-javadoc-jar-for-maven-based-project/

### Youtube:

1. [Intro to JavaDoc - 1 of 2](https://www.youtube.com/watch?v=CJxMwbJPisw)
2. [Intro to JavaDoc - 2 of 2](https://www.youtube.com/watch?v=Ls-NHebXY20)
3. [Lesson 07 : JavaDoc and Unit Tests](https://www.youtube.com/watch?v=McE6QTFt3uk&t=1336s)