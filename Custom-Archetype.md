## Example:

### Generate New Archetype:

```
mvn archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-archetype -DarchetypeVersion=1.4
```

### After updating the custom Archetype

```
$ mvn clean install -U
```
> -U means force update of dependencies.

### Generate new Maven Project

```
mvn archetype:generate -DarchetypeArtifactId=ucp-based -DarchetypeGroupId=com.zhamri.proj -DarchetypeVersion=1.0 -DgroupId=com.zhamri -DartifactId=MyProject -Dversion=1.0
```

### References:

1. https://maven.apache.org/guides/introduction/introduction-to-archetypes.html
1. https://maven.apache.org/archetypes/maven-archetype-archetype/
1. https://maven.apache.org/guides/mini/guide-creating-archetypes.html
1. http://maven.apache.org/archetype/archetype-models/archetype-descriptor/archetype-descriptor.html
1. https://maven.apache.org/archetype/archetype-models/archetype-catalog/archetype-catalog.html
1. https://rhuanrocha.net/2018/10/13/creating-a-custom-maven-archetype/
1. https://betoneful.com/tech/how-to-make-your-own-maven-archetype/
1. https://simone-folino.blogspot.com/2012/09/create-and-install-custom-maven.html
1. https://www.luckyryan.com/2013/02/15/create-maven-archetype-from-existing-project/



