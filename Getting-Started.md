EJGEngine is designed to be used on a **Windows** or **macOS** device. *More may be added soon!*<br>
Only [Maven](https://maven.apache.org/) compile is supported right now. Gradle will be added in future updates!<br>

> [!CAUTION]
> The engine is currently at an **early development** state. This means that the whole project structure can change from one moment to another. **BE AWARE!**

<br><br>



# Download Dependencies
## Java
Java is a *class-based/object-oriented* programming language. EJGEngine is written in Java and if you are planning to use the engine, you will write with Java to.<br>
So, to use EJGEngine you need to install Java, version **17** or *higher*. You can download it from the official [Oracle Java download page](https://www.oracle.com/java/technologies/downloads/).<br>
Make sure to download the correct version for your OS (macOS or Windows).<br><br>

## IDE
An Intergrated Development Environment (IDE) is an applocation that a developper supports with the creation of software/applications. You need this to edit your Java files.<br>
There are a lot of IDE's to choose from. We recommend to use [IntelliJ IDEA](https://www.jetbrains.com/idea/).<br>

### IntelliJ IDEA
What makes IntelliJ the "recommended" option is because it offers a lot of options and an user friendly expierence.<br>
IntelliJ is paid **BUT** there is a **free** option called the **Community Edition**.<br>
Download IntelliJ [here](https://www.jetbrains.com/idea/download/).<br>

> [!NOTE]
> If you want the free version, download the Community Edition below the paid one!

### Eclipse
[Eclipse](https://eclipseide.org/) is a free and open-source IDE. One of the most used Java development tool.<br>
Download Eclipse [here](https://www.eclipse.org/downloads/packages/).<br><br><br>



# Create EJGEngine project - IntelliJ & Maven
There are a lot of ways to create your first game using EJGEngine. But we provide a easy option with maven. This tutorial will only cover the creation of a **Maven** project using **IntelliJ IDEA**.<br>

> [!WARNING]
> Make sure that you have installed Java correctly.<br>
> Open **Terminal** en write `java -version`.<br>
> If the output is: Java version 17 or higher you are good!

<br>

## Creating a Java project
1. Open **IntelliJ IDEA** on your computer.
2. Click on **New Project**.
3. Enter a name for your project like `TestGame` or `EGJEngineProject`.
> [!NOTE]
> Use capital letters on the start of your project name!
4. Choose a **Location** to store your project.
5. Make sure that **Language** is set to `Java` and **Build system** set to `Maven`.
6. By **JDK** you can choose the Java version you have installed.<br>

7. At **Advanced Settings** > **GroupId** you can do `me.my-name-here` example `me.collebol`.
8. Click on **Create**. And you have created your Java project!<br><br>


## Adding EJGEngine to your project

> [!WARNING]
> EJGEngine is currently in development. Dependencies are only available through GitHub Packages, and you will need a Personal Access Token (PAT) to use them. For more information on how to set up and use a PAT, please refer to the [Setup PAT]().<br>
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


5. Reload Maven. You can do it like: **Right click pom.xml** > **Maven** > **Reload project**
6. You have successfully installed EJGEngine to your Java project!<br><br>

## Next step:
- [EJGEngine Basics](https://github.com/ColleBoll/EJGEngine/wiki/EJGEngine-Basics)