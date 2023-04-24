# Useful Tips
* You can output the generated poms with the following option: `-Dpolyglot.dump.pom=pom.xml` just keep in mind that pom.xml takes precedence over pomless configuration, so maybe choose a different name if you only like to use this for debug purpose!

# Overwrite Group and Artifact IDs

The group id of generated poms is inherited from the parent pom, while the artifact id is derived from the directory, in which the polygot file is located. Within a reactor build, this id pair has to be unique. 

You can influence this behavior by creating a build.properties in the same directory as the polygot file you want to modify, with the following entries:
```properties
pom.model.groupId=my.group.id
pom.model.artifactId=my.custom.artifact.id
```

There are even [more properties](https://github.com/takari/polyglot-maven/blob/master/polyglot-common/src/main/java/org/sonatype/maven/polyglot/mapping/Mapping.java#L26-L33) supported, here is a full list:

```properties
pom.model.name = <custom name of the module>
pom.model.description = <custom description of the module>
pom.model.url = <project page of the module>
pom.model.packaging = <different packaging type> (not much useful here)
pom.model.version = <custom version of the module>
pom.model.groupId = <custom group id of the module>
pom.model.artifactId = <custom artifact id of the module>
pom.model.property.<custom property> = <custom value> ( see 'Define Properties' section below)
```

Use Case:
- A project with multiple _features_ or _plugins_ directories.

Example:
```
project/
 +- component-A/
 |   +- plugins/
 |   |   + plugin1/
 |   |   + ...
 |   |   + build.properties     containing
 |   |                            pom.model.artifactId=component-a.features
 |   |                            tycho.pomless.parent=../../pom.xml
 |   |
 |   +- features/
 |       + feature1/
 |       + ...
 |       + build.properties     containing
 |                                pom.model.artifactId=component-A.features
 |                                tycho.pomless.parent=../../pom.xml
 |
 +- component-B/
 |   +- plugins/
 |   |   + ...
 |   |   + build.properties     containing
 |   |                            pom.model.artifactId=component-B.plugins
 |   |                            tycho.pomless.parent=../../pom.xml
 |   |
 |   +- features/
 |       + ...
 |       + build.properties     containing
 |                                pom.model.artifactId=component-B.features
 |                                tycho.pomless.parent=../../pom.xml
 |
 +- releng/
 +- products/
 +- pom.xml             parent.pom with module entries for 
                            <module>component-A/plugins</module>
                            <module>component-A/features</module>
                            <module>component-B/plugins</module>
                            <module>component-B/features</module>
                            <module>releng</module>
                            <module>products</module>
                            
```

# Define Properties

You can define properties for a Maven-module by adding entries like `pom.model.property.<custom-property-id> = <custom value>` to the `build.properties` file in the same directory like the polyglot file. Each entry results in one property and as many (distinct) entries as desired can be added.

Example:
The following entries in a `build.properties` file
```properties
pom.model.property.my-property = a-value
pom.model.property.another.flag = true
```
is equivalent to the following properties-section in the polyglot-pom within the same directory:
```xml
<properties>
  <my-property>a-value</my-property>
  <another.flag>true</another.flag>
</properties>
```

# Declare Test-Plugins

By default, Tycho-pomless detects a Plug-in as 'Test Plug-in' if its `Bundle-SymbolicName` ends with ".test" or ".tests" and accordingly assigns it the packaging-type `eclipse-test-plugin` in the polyglot file.

In case your 'Test Plug-in' does not comply with that naming-convention (or a matching Plug-in is not meant to be a 'Test Plug-in'), you can enforce the project's packaging-type using a `pom.model.packaging` entry in the project's `build.properties` file:

To enforce a 'Test Plug-in' set
```properties
pom.model.packaging = eclipse-test-plugin
```
To enforce an ordinary Plug-in set
```properties
pom.model.packaging = eclipse-plugin
```
This is equivalent to a `<packaging>eclipse-(test-)plugin</packaging>` element in a `pom.xml`.

# Specify Parent path

By default, Maven/Tycho-pomless assumes a project's parent in the parent directory.
You can specify the relative path to the project's parent using a `tycho.pomless.parent = <custom path to parent>` entry in the `build.properties` file. The parent's `groupId`, `artifactId` and `version` (GAV) is read from the pom encountered at the specified location.
As usual, the file name is assumed to be `pom.xml` if a directory is specified.

For example:
```properties
tycho.pomless.parent = ../releng/common-parent
```
is equivalent to a pom.xml with content
```xml
<parent>
	<groupId>foo.bar</groupId>
	<artifactId>parent</artifactId>
	<version>1.2.3-SNAPSHOT</version>
	<relativePath>../releng/common-parent</relativePath>
</parent>
```
Assuming the GAV in the pom at `../releng/common-parent/pom.xml` is `foo.bar:parent:1.2.3-SNAPSHOT`.