<h1 align="center">
    DEVELOPMENT
</h1>

---

## Table of Content

1. [Requirements](#requirements)
2. [Pick Your IDE](#pick-your-ide)
3. [Setup Working Environment](#setup-working-environment)
4. [Testing](#testing)

---

## Requirements

> If your system can handle your IDE, then you are good to go.<br>
> Still, you are going to need some additional programs to get the job done.

1. [**JDK 17**](https://jdk.java.net/) or higher.
2. [**Maven 3.8**](https://maven.apache.org/download.cgi) or higher. (_If you are using Java IDE such as IntelliJ,
   Eclipse, NetBeans then you do NOT have to download and install Maven_)
3. Java Code Editor/IDE.

## Pick Your IDE

> There are a lot of options for you to choose. You can even do it on Notepad from Windows.<br>
> I personally use **_NetBeans IDE_** for graphical designing and **_IntelliJ IDE_** for everything else.

Here are my recommendations:

* [IntelliJ IDE](https://www.jetbrains.com/idea/download/)
* [Eclipse](https://www.eclipse.org/ide/)
* [Netbeans](https://netbeans.apache.org/download/)
* [VSCode](https://code.visualstudio.com/#alt-downloads) / [VSCodium](https://github.com/vscodium/vscodium/releases/tag/1.83.0.23277)

## Setup Working Environment

There is no specific configuration for program to work (as it is intended for ease of use/plug and play).<br>
However, if you are using **_IntelliJ IDEA_** and are looking for some configurations. Here are what I am using:

1. JAR Application
   * Name: Preview
   * Path to JAR: _${project.build.directory}_/InteractiveDeckDesktop-_${project.version}_.jar
   * VM Options: `-Dlog.level=DEBUG`
   * Working directory: _${project.basedir}_
   * Before launch:
     * Run Another Configuration: Build
2. Maven Goals
   * Name: Build
   * Run: `clean package -Dmaven.test.skip=true`
3. Maven Goals
   * Name: Publish
   * Run: `clean test validate package -Ddetails=true`

> Placeholders **${...}** must be replaced with actual values.<br>
> - **${project.build.directory}**: **_target/_** folder located inside source folder.
> - **${project.version}**: Current version of project.
> - **${project.basedir}**: Source folder.

## Testing

To test classes without errors with Log. Please add `-Dlog.enabled=false` to redirect all logs to **System.out** and **System.err**.