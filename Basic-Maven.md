## How to:

### Get help:

```
$ mvn compiler:help -Ddetail=true
$ mvn javadoc:help -Ddetail=true
$ mvn help:effective-pom
$ mvn help:describe -Dplugin=compiler
```

### Run maven command:

```
$ mvn install
$ mvn compiler:compile
```

### Create eclipse project:

```
$ mvn eclipse:eclipse
```

### Compile all Java files:
>Must run from the directory where POM.xml located.
```
$ mvn compile
```

### Generate Jar file:

```
$ mvn package
```

### Run Java Project:

```
$ java -cp target/test123-1.0.0.jar com.zhamri.Hello
```

### Clean Project:

```
$ mvn clean
```

### Combine Maven Phase:

Examples:
```
$ mvn clean compile
$ mvn clean install
```

### Maven Local Directory:

```
/Users/zhamricheani/.m2/
```

Example (junit)
```
/Users/zhamricheani/.m2/repository/junit/junit/4.12/junit-4.12.jar
```

### Run Plug-in:

```
$ mvn jetty:run
```

### Maven Repository
1. Archetype Info
2. Dependency Info

### Copy dependencies from maven repository

```
$ mvn dependency:copy-dependencies
```

### To see what was happening:
>Must have the internet connection
```
$ mvn help:effective-pom
```

### Debug

Examples:
```
$ mvn -X compile
$ mvn -X test
```

### Maven Remote Repositories:

1. https://mvnrepository.com/
2. http://repo.maven.apache.org/maven2/

### Search Maven Dependency:
1. https://search.maven.org/

### References:

1. https://maven.apache.org/index.html
1. https://en.wikipedia.org/wiki/Apache_Maven
