# Directory Structure
### POM file
1. yourMavenProject/pom.xml

### Main Location
1. yourMavenProject/src/main/java
1. yourMavenProject/src/main/resources

### Test Location
1. yourMavenProject/src/test/java
1. yourMavenProject/src/test/resources

### Web Application Location
1. yourMavenProject/src/test/webapp

---
### Create Directories
Examples:
```
$ mkdir -p src/main/java
$ mkdir -p src/test/java
$ mkdir -p src/main/java/com/soc/sitw3054
```

### Create New `pom.xml`
Examples: (go to `yourMavenProject` directory)
```
$ touch pom.xml
```
### Create New Java File
Examples:
```
$ touch src/main/java/com/soc/sitw3054/HelloWorld.java
```

### Test Maven Project
```
$ mvn package
```
### Run Java Program
Example: (go to the `target` directory)
```
$ java -cp yourMavenProject-1.0.jar com.soc.stiw3054.HelloWorld
```

### References:
1. https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html
1. https://maven.apache.org/guides/introduction/introduction-to-the-pom.html






