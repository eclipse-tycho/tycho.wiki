## How do I disable P2 mirrors?

Often times eclipse.org redirects P2 repository requests to a another P2 mirror repository.
This mirror might be broken, unavailable or mirroring might not be desired.

To disable the usage of P2 mirrors and force all downloads to go directly to the specified server specify the following maven command line parameter.

`-Dtycho.disableP2Mirrors=true`

It is also possible to set this property in a user/global settings.xml file. Here is settings.xml snippet:

```
<profiles>
   ...
   <profile>
     <id>p2</id>
     <properties>
       <tycho.disableP2Mirrors>true</tycho.disableP2Mirrors>
     </properties>
   </profile>
 </profiles>
 
 <activeProfiles>
   ...
   <activeProfile>p2</activeProfile>
 </activeProfiles>
```

Whether to use proxy or not is environment-specific configuration and as such does not belong in a pom.xml in the source tree.

## Where can I find the Maven generated documentation for the Tycho plug-ins?

The documentation is available at:

https://tycho.eclipseprojects.io/doc/latest/

## How do I use a different compiler version

Tycho always ships with latest Eclipse Compiler release by default. If you want you can always use an older (or never) release of Eclipse Compiler with this configuration:

```xml
<plugin>
  <groupId>org.eclipse.tycho</groupId>
  <artifactId>tycho-compiler-plugin</artifactId>
  <version>${tycho-version}</version>
  <dependencies>
    <dependency>
      <groupId>org.eclipse.jdt</groupId>
      <artifactId>ecj</artifactId>
      <version><!-- Your version here --></version>
    </dependency>
  </dependencies>
</plugin>
```

For example you can find all released versions here: https://mvnrepository.com/artifact/org.eclipse.jdt/ecj

Snapshot releases can be found here: https://repo.eclipse.org/content/repositories/eclipse-snapshots/org/eclipse/jdt/ecj

### Using `javac` as compiler
As an alternative you can use `javac` as the compiler backend with Tycho:

```xml
<plugin>
	<groupId>org.eclipse.tycho</groupId>
	<artifactId>tycho-compiler-plugin</artifactId>
	<version>${tycho.version}</version>
	<configuration>
		<compilerId>javac</compilerId>
	</configuration>
</plugin>
```

