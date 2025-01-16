# Getting Started with EJGEngine

EJGEngine is designed to be used on **Windows** or **macOS** devices. *More platforms may be added soon!*<br>
Currently, only [Maven](https://maven.apache.org/) is supported for compilation. Gradle support will be added in future updates!<br>

> [!CAUTION]
> The engine is currently in an **early development** state. This means that the whole project structure can change at any time. **BE AWARE!**

<br><br>

## Download Dependencies

### Java
Java is a *class-based, object-oriented* programming language. EJGEngine is written in Java, so you will also write your code in Java.<br>
To use EJGEngine, you need to install Java version **17** or *higher*. You can download it from the official [Oracle Java download page](https://www.oracle.com/java/technologies/downloads/).<br>
Make sure to download the correct version for your OS (macOS or Windows).<br><br>

### An Integrated Development Environment (IDE)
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

> [!WARNING]
> EJGEngine is currently in development. Dependencies are only available through GitHub Packages, and you will need a Personal Access Token (PAT) to use them. For more information on how to set up and use a PAT, please refer to the [Setup PAT](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry#authenticating-to-github-packages).<br>
> Add your GitHub token to your `settings.xml` in your `~/.m2/` folder:
> ```xml
> <settings>
>     <servers>
>       <server>
>         <id>github</id>
>         <username>YOUR-GITHUB-USERNAME</username>
>         <password>YOUR-GITHUB-TOKEN</password>
>       </server>
>     </servers>
> </settings>
> ```

1. Go to your `pom.xml`.
2. Add the following repository to your `pom.xml`:
```xml
<repositories>
    <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/ColleBoll/EJGEngine</url>
    </repository>
</repositories>
```
3. Add the following dependency to your `pom.xml`:
```xml
<dependencies>
    <dependency>
        <groupId>me.collebol</groupId>
        <artifactId>ejgengine</artifactId>
        <version>VERSION-HERE</version>
    </dependency>
</dependencies>
```
4. Change `VERSION-HERE` to the version of EJGEngine you want to use.
> [!NOTE]
> If you are using Windows: `v0.1.2-windows`.
> 
> If you are using macOS: `v0.1.2-macos-x86_64`.<br>
> **x86_64** stands for Intel, if you are using Apple chip change to: `v0.1.2-macos-aarch64`.
> 
> To get the latest version see [releases](https://github.com/ColleBoll/EJGEngine/releases).


5. Reload Maven.
- **Right-click** `pom.xml` > **Maven** > **Reload project**
6. You have successfully installed EJGEngine to your Java project!<br><br>

## Next step:
- [Starting with EJGEngine](https://github.com/ColleBoll/EJGEngine/wiki/Starting-with-EJGEngine)