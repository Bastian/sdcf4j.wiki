Welcome to the sdcf4j wiki!

Sdcf4j is a **s**imple **D**iscord **c**ommand **f**ramework **for** **J**ava, supporting [Javacord](https://github.com/BtoBastian/Javacord), [JDA](https://github.com/DV8FromTheWorld/JDA) and [Discord4J](https://github.com/austinv11/Discord4J). It helps you creating commands within seconds in a clean and simple way.

A ping command is as easy as this:
```java
@Command(aliases = "!ping", description = "Pong!")
public String onPingCommand() {
    return "Pong!";
}
```

## Download
Sdcf4j uses Maven to manage it's dependencies.
```xml
<repository>
  <!-- The repo for the sdcf4j -->
  <id>sdcf4j-repo</id>
  <url>http://repo.bastian-oppermann.de</url>
</repository>
...
<!-- The core module -->
<dependency>
  <groupId>de.btobastian.sdcf4j</groupId>
  <artifactId>sdcf4j-core</artifactId>
  <version>LATEST</version>
</dependency>
<!-- The module for your prefered lib-->
<dependency>
  <groupId>de.btobastian.sdcf4j</groupId>
  <!-- Possible artifact ids: sdcf4j-javacord, sdcf4j-jda, sdcf4j-jda3, sdcf4j-discord4j -->
  <artifactId>sdcf4j-javacord</artifactId>
  <version>LATEST</version>
</dependency>
```

You always need the core module. Depending on your used library you either have to use **`sdcf4j-javacord`**, **`sdcf4j-jda`**, **`sdcf4j-jda3`** or **`sdcf4j-discord4j`**. Take a look at the [README.md](https://github.com/BtoBastian/sdcf4j/blob/master/README.md) file to find out what's the latest version.

> Note: If you don't like Maven you can use Gradle, too, or download the .jar files yourself at [Jenkins](http://ci.ketrwu.de/job/sdcf4j/branch/master/lastSuccessfulBuild/).

## JavaDocs
The latest JavaDocs can be found here: [JavaDocs](http://ci.ketrwu.de/job/sdcf4j/branch/master/de.btobastian.sdcf4j$sdcf4j-core/javadoc/)

## Getting started

**[Getting Started](https://github.com/BtoBastian/sdcf4j/wiki/Getting-Started)**