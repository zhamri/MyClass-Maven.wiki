## Maven Lifecycle/Phase:
Example:
```
1. validate (check pom.xml and the file structure)
2. compile
3. test
4. package (create a jar file)
5. install (install to local maven repository)
6. deploy (upload to the remote repository)
```

### Run the command and see the output

```
$ mvn help:describe -Dcmd=clean  
$ mvn help:describe -Dcmd=install
$ mvn help:describe -Dcmd=deploy
```
### Example: Part of the output
> It is a part of the lifecycle for the POM packaging 'maven-archetype'. This lifecycle includes the following phases:
> * validate: Not defined
> * initialize: Not defined
> * generate-sources: Not defined
> * process-sources: Not defined
> * generate-resources: Not defined
> * process-resources: org.apache.maven.plugins:maven-resources-plugin:resources
> * compile: Not defined
> * process-classes: Not defined
> * generate-test-sources: Not defined
> * process-test-sources: Not defined
> * generate-test-resources: Not defined
> * process-test-resources: org.apache.maven.plugins:maven-resources-plugin:testResources
> * test-compile: Not defined
> * process-test-classes: Not defined
> * test: Not defined
> * prepare-package: Not defined
> * package: org.apache.maven.plugins:maven-archetype-plugin:jar
> * pre-integration-test: Not defined
> * integration-test: org.apache.maven.plugins:maven-archetype-plugin:integration-test
> * post-integration-test: Not defined
> * verify: Not defined
> * install: org.apache.maven.plugins:maven-install-plugin:install, org.apache.maven.plugins:maven-archetype-plugin:update-local-catalog
> * deploy: org.apache.maven.plugins:maven-deploy-plugin:deploy



### Describe compiler plugin:

```
$ mvn help:describe -Dplugin=compiler
```

### Example: Part of the output

> Name: Apache Maven Compiler Plugin  
> Description: The Compiler Plugin is used to compile the sources of your
>   project.  
> Group Id: org.apache.maven.plugins  
> Artifact Id: maven-compiler-plugin  
> Version: 3.7.0  
> Goal Prefix: compiler  
> 
> This plugin has 3 goals:
> 
> compiler:compile  
>   Description: Compiles application sources  
> 
> compiler:help  
>   Description: Display help information on maven-compiler-plugin.  
>     Call mvn compiler:help -Ddetail=true -Dgoal=`<goal-name>` to display
>     parameter details.  
> 
> compiler:testCompile  
>   Description: Compiles application test sources.
> 
> For more information, run 'mvn help:describe [...] -Ddetail'


### Display more information:

```
$ mvn compiler:help -Ddetail=true -Dgoal=compile  
```

### Display plugin properties:

```
$ mvn help:describe -Dcmd=compiler:compile -Ddetail  
$ mvn compiler:compile -Dmaven.compiler.verbose=true
```

> Note: *maven.compiler.verbose* can be obtained after running  -Ddetail command.

### References:

1. https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html
1. https://maven.apache.org/plugins/index.html


