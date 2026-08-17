# Documentation

The latest version of Tycho's modules documentation is at https://tycho.eclipseprojects.io/doc/latest/.

# How to start

To use the Tycho build extension, add the following configuration in your parent POM:
```xml
<properties>
   <tycho-version>3.0.1</tycho-version>
</properties>

<build>
   <plugins>
      <plugin>
         <groupId>org.eclipse.tycho</groupId>
         <artifactId>tycho-maven-plugin</artifactId>
         <version>${tycho-version}</version>
         <extensions>true</extensions>
      </plugin>
   </plugins>
</build>
```
See the [release notes](https://github.com/eclipse/tycho/blob/master/RELEASE_NOTES.md) for a list of newer available Tycho versions.


# Getting Tycho SNAPSHOTS

If you want to use the latest development version of Tycho, update the <tt>tycho-version</tt> property accordingly and add the following Maven repository containing the Tycho snapshots in your parent POM:

```xml
<pluginRepositories>
   <pluginRepository>
      <id>tycho-snapshots</id>
      <url>https://repo.eclipse.org/content/repositories/tycho-snapshots/</url>
   </pluginRepository>
</pluginRepositories>
```

## Configure snapshots repository globally
**If you using the tycho-pomless extension** or you want to make the Tycho development version available in all your builds, you need to add the tycho-snapshots repository in your settings.xml instead:

```xml
<settings>
   <profiles>
      <profile>
         <id>tycho-snapshots</id>
         <pluginRepositories>
            <pluginRepository>
               <id>tycho-snapshots</id>
               <url>https://repo.eclipse.org/content/repositories/tycho-snapshots/</url>
               <releases>
                  <enabled>false</enabled>
               </releases>
            </pluginRepository>
         </pluginRepositories>
      </profile>
   </profiles>

   <activeProfiles>
      <activeProfile>tycho-snapshots</activeProfile>
   </activeProfiles>

</settings>
```

# Providing an integration test

Often the best way to get a problem fixed is providing a project reproducing the problem. Even better providing it in the form of an integration test that way it is ensured that the problem do not arise any time later again.
Creating an integration-test in most cases only require some simple steps:

1. [Fork](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) the Tycho repository
2. Create a new branch (name it e.g. `issue_<number>_reproducer`)
3. Create a new project folder and add a test case as described in the [CONTRIBUTING](https://github.com/eclipse/tycho/blob/master/CONTRIBUTING.md#writing-tycho-integration-tests) document
4. Push your changes and create a pull-request

Additionally we offer a [skill](https://github.com/eclipse-tycho/tycho/tree/main/.agents/skills/tycho-its) that can be used with AI Agents to create/modify integration tests.
