# Compiling code for older java releases

Tycho requires Java 17 to run the build, but you can still use older jdks to build your code using toolchains.
Just keep in mind the following:

1. Compiling for old releases is made available **on a best effort basis** and support for non-modular JVM (JDK < 9) will likely be [dropped in Tycho 3.x line](https://github.com/eclipse/tycho/issues/522)
2. If you still need to compile legacy code, it might be easier to simply use an older `tycho-version` from maven central.
3. If you find a bug the best is to provide a good small reproducer and be prepared that if you don't provide a fix or pay someone to do so it is very unlikely it will ever get fixed.

## Example using JDK8

Tycho contains one example of an integration test that is using a JDK8 you can find it [here](https://github.com/eclipse/tycho/tree/tycho-2.7.x/tycho-its/projects/compiler.jdt.bree.java8), the important parts are:
1. make sure you have a [toolchain.xml](https://maven.apache.org/plugins/maven-toolchains-plugin/toolchains/jdk.html) setup to point to a true Java 8 JDK, see an example [here](https://github.com/eclipse/tycho/blob/3a77226bb252bc85879dfbb86838a5565d7d2d1f/toolchains-gh.xml#L15-L21).
2. Make sure your bundle contains a `Bundle-RequiredExecutionEnvironment: JavaSE-1.8`
3. configure the `tycho-compiler-plugin` with at least the following settings (see [Issue #51](https://github.com/eclipse/tycho/issues/51)):
```xml
<useJDK>BREE</useJDK>
<deriveReleaseCompilerArgumentFromTargetLevel>false</deriveReleaseCompilerArgumentFromTargetLevel>
```
## Configuring an older ECJ for compiling to older java target levels:

For general configuration of the compiler see [here](https://github.com/eclipse-tycho/tycho/wiki/Frequently-asked-questions#how-to-use-a-different-compiler-version-or-a-compiler-like-javac), since version 3.39.0 of ECJ it does no longer support target levels < 1.8 if you need that configure Tycho like that:

```xml
<plugin>
  <groupId>org.eclipse.tycho</groupId>
  <artifactId>tycho-compiler-plugin</artifactId>
  <version>${tycho-version}</version>
  <dependencies>
    <dependency>
      <groupId>org.eclipse.jdt</groupId>
      <artifactId>ecj</artifactId>
      <version>3.38.0</version>
    </dependency>
  </dependencies>
</plugin>
```

