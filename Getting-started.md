In this Chapter we will cover how to setup Ansi in your own projects.

## Requirements
To use this library, you will need a fully featured Java compiler of version 11 or higher. If you write your code in an Editor or use an IDE is up to you.

## Importing the library
### Standalone
If you prefer to add your dependencies manually by adding the jar, you just have to grab the jar and add it to your classpath.

### Gradle
If you prefer Gradle, edit your build.gradle file (namely the dependencies section) by adding
```
implementation 'dev.thatsnasu:Ansi:1.1.0'
```
to it, so it looks similar to something like this:
```
dependencies {
    implementation 'dev.thatsnasu:Ansi:1.1.0'
}
```
Done? You're all set!

### Maven
If you prefer Maven, edit your pom.xml file by adding
```
<dependency>
    <groupId>dev.thatsnasu</groupId>
    <artifactId>Ansi</artifactId>
    <version>1.1.0</version>
</dependency>
```
into the `<dependencies>` section. You're set!

### For anything else
please head over to [maven central](https://search.maven.org/artifact/dev.thatsnasu/Ansi) and pick the release you like to find the code you need.

---

In the next chapter, we will cover how to [color text with predefined colors](https://github.com/thatsnasu/ansi/wiki/Coloring-with-predefined-Colors).