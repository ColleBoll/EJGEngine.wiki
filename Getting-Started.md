# Getting Started with EJGEngine

EJGEngine is designed to be used on **Windows** or **macOS** devices. *More platforms may be added soon!*<br>
In this wiki we will only tell how to use EJGEngine with [Maven](https://maven.apache.org/). Gradle is supported (version 0.1.4 >).<br>

> [!CAUTION]
> The engine is currently in an **early development** state. This means that the whole project structure can change at any time. **BE AWARE!**

<br><br>

## Download Dependencies

### Java
Java is a *class-based, object-oriented* programming language. EJGEngine is written in Java, so you will also write your code in Java.<br>
To use EJGEngine, you need to install Java version **17** or *higher*. You can download it from the official [Oracle Java download page](https://www.oracle.com/java/technologies/downloads/).<br>
Make sure to download the correct version for your OS (macOS or Windows).<br>

> [!NOTE]
> Read the [Oracle No-Fee Terms and Conditions](https://www.oracle.com/downloads/licenses/no-fee-license.html).<br>
> You should be okay using OracleJDK (Oracle Java Development Kit) for personal use.<br>
> If you want to make a commercial game consider downloading [OpenJDK](https://openjdk.org) or buy a Oracle JDK license.
<br>

### Integrated Development Environment (IDE)
An Integrated Development Environment (IDE) is an application that supports developers in creating software. You need this to edit your Java files.<br>
There are many IDEs to choose from. We recommend using [IntelliJ IDEA](https://www.jetbrains.com/idea/).<br>

#### IntelliJ IDEA
IntelliJ IDEA is recommended because it offers many features and a user-friendly experience.<br>
IntelliJ is paid, **BUT** there is a **free** option called the **Community Edition**.<br>
Download IntelliJ [here](https://www.jetbrains.com/idea/download/).<br>

> [!NOTE]
> If you want the free version, download the Community Edition below the paid one!

#### Eclipse
[Eclipse](https://eclipseide.org/) is a free and open-source IDE, and one of the most used Java development tools.<br>
Download Eclipse [here](https://www.eclipse.org/downloads/packages/).<br><br><br>

## Create EJGEngine Project - IntelliJ & Maven

There are many ways to create your first game using EJGEngine. This tutorial will cover creating a **Maven** project using **IntelliJ IDEA**.<br>

> [!WARNING]
> Make sure that you have installed Java correctly.<br>
> Open **Terminal** and type `java -version`.<br>
> If the output is: Java version 17 or higher, you are good to go!

<br>

### Creating a Java Project
1. Open **IntelliJ IDEA** on your computer.
2. Click on **New Project**.
3. Enter a name for your project, like `TestGame` or `EJGEngineProject`.
> [!NOTE]
> Use capital letters at the start of your project name!
4. Choose a **Location** to store your project.
5. Ensure that **Language** is set to `Java` and **Build system** is set to `Maven`.
6. For **JDK**, choose the Java version you have installed.<br>
7. In **Advanced Settings** > **GroupId**, you can use `me.my-name-here`, for example, `me.collebol`.
8. Click on **Create**. You have now created your Java project!<br><br>

### Adding EJGEngine to Your Project
To get the EJGEngine dependency you can download it now via Maven Central. (Previously only via GitHub packages).

1. Go to your `pom.xml`.
2. Add the following repository to your `pom.xml`:
> [!NOTE]
> You can search through different versions [here](https://central.sonatype.com/artifact/org.collebol/EJGEngine)
> Change `VERSION-HERE` to your preferred version. Like `v0.1.4`.

```xml
<dependencies>
    <dependency>
        <groupId>org.collebol</groupId>
        <artifactId>EJGEngine</artifactId>
        <version>VERSION-HERE</version>
        <classifier>OPERATING-SYSTEM</classifier>
    </dependency>
</dependencies>
```

3. Change `OPERATING-SYSTEM` to the native of EJGEngine you want to use.
> [!NOTE]
> If you are using Windows: `windows`.
> 
> If you are using macOS: `macos-x86_64`.<br>
> **x86_64** stands for Intel, if you are using Apple chip change to: `macos-aarch64`.

> [!IMPORTANT]
> Currently `<classifier></classifier>` has no function. So you could add for example Windows natives on macOS, or no classifier at al. This will get a function in future updates. So to be future proof add your OS system.

4. To download the documentation within the code add the following dependency:
```xml
<dependencies>
    <dependency>
        <groupId>org.collebol</groupId>
        <artifactId>EJGEngine</artifactId>
        <version>VERSION-HERE</version>
        <classifier>javadoc</classifier>
    </dependency>
</dependencies>
```

5. Reload Maven.
- **Right-click** `pom.xml` > **Maven** > **Reload project**
6. You have successfully installed EJGEngine to your Java project!<br><br>

## Next step:
- [Starting with EJGEngine](https://github.com/ColleBoll/EJGEngine/wiki/Starting-with-EJGEngine)