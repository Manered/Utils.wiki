Yet Another Manered Utility (YAML) is a library providing useful utilities for Bukkit/Spigot plugin development.

## Getting Started
**Installation:**

If you're using Maven do the following:
1. Add the package dependencies to the dependencies element of your project pom.xml file, replacing `{LATEST_VERSION}` with the latest version of YAML:
> ```xml
> <dependency>
>   <groupId>dev.manere</groupId>
>   <artifactId>utils</artifactId>
>   <version>{LATEST_VERSION}</version>
> </dependency>
> ```
2. Install the package using `mvn install`
***
If you're using Gradle do the following:

1. Add the package dependencies to your `build.gradle` file (Gradle Groovy) or `build.gradle.kts` file (Kotlin DSL) file, replacing `{LATEST_VERSION}` with the latest version of YAML:

> Example using Gradle Groovy:
> ```gradle
> dependencies {
>     implementation 'dev.manere:utils:{LATEST_VERSION}'
> }
> ```
> Example using Kotlin DSL:
> ```kt
> dependencies {
>     implementation("dev.manere:utils:{LATEST_VERSION}")
> }
> ```

2. Add the repository to your `build.gradle` file (Gradle Groovy) or `build.gradle.kts` file (Kotlin DSL) file.

> Example using Gradle Groovy:
> ```gradle
> repositories {
>     maven {
>         url = uri("https://maven.pkg.github.com/Manered/YetAnotherManeredUtility")
>         credentials {
>             username = project.findProperty("gpr.user") ?: System.getenv("USERNAME")
>             password = project.findProperty("gpr.key") ?: System.getenv("TOKEN")
>         }
>    }
> }
> ```
> Example using Kotlin DSL:
> ```kt
> repositories {
>     maven {
>         url = uri("https://maven.pkg.github.com/Manered/YetAnotherManeredUtility")
>         credentials {
>             username = project.findProperty("gpr.user") as String? ?: System.getenv("USERNAME")
>             password = project.findProperty("gpr.key") as String? ?: System.getenv("TOKEN")
>         }
>     }
> }
> ```

3. After you've done that add the following code to your main (with the `onEnable()` and `onDisable()` methods) plugin class:
> Example:
> ```java
> package dev.manere.example;
> 
> import dev.manere.utils.library.Utils;
> 
> public final class ExamplePlugin {
>     public static Utils yamlLib;
> 
>     @Override
>     public void onEnable() {
>         yamlLib = new Utils(this);
>     }
> }
> ```

