# How to begin with EJGEngine?
If you have EJGEngine installed in your project as dependency you are good to go. If you did not do it yet, please follow the tutorial how to install [here](https://github.com/ColleBoll/EJGEngine/wiki/Getting-Started#adding-ejgengine-to-your-project).

<br><br>

## How to start the engine? IntelliJ IDEA
You have a clean Java project with EJGEngine added to it. But how do I start the engine so i can use it?

1. **Create a Main class:**<br>
If you are using IntelliJ most likely the IDE has already made a Main class for you.<br>
<img width="300" alt="screen main class" src="https://github.com/user-attachments/assets/7526e4db-fa1b-43f5-8ba1-ba00b85e59f4" /> <br>
If this is not the case, you can make a Main class as follows:
- **Right-click directory, example:** `me.myname` > **new** > **Java Class** <br> 
Give it the name: `Main`. Hit Enter on your keyboard.

2. **Extend the EJGEngine class:**<br>
To add the engine to your Main class, you have to extend it so you can implement the right methods.<br>
Write the following after `public class Main >>extends EJGEngine<<`:<br>
<img width="300" alt="screen extend engine" src="https://github.com/user-attachments/assets/47ed58f4-74dd-4e7f-b27e-c0134059880b" /><br>
Import the EJGEngine class.

3. **Implement methods:**<br>
Now the line where you have extended EJGEngine is red underlined.<br>
You have to implement the methods in de EJGEngine class.
- **Hold your mouse above the red line** > **Click: implement methods** > **Select everything** > **Click: OK**

4. **Create a main() method:**<br>
The `main()` method holds the code that will be executed when running your application.<br>
So you have to add the method to your Main class. Add the following code above your `setup()` method:
```java
public static void main(String[] args) {
    
}
```
Now you have something like this:<br>
<img width="300" alt="screen main method" src="https://github.com/user-attachments/assets/71857730-6dab-45e5-a84e-cb91321dbf99" /><br>

5. **Create a Main object:**
If you have some understanding of Java, you know that it is a [OOP](https://www.w3schools.com/java/java_oop.asp) language.<br>
So to run the EJGEngine methods we have to create a object out of our Main class.<br>
Add the following code to your `main()` method:
```java
Main main = new Main();
main.start();
```
Your `main()` method will look like this:<br>
<img width="500" alt="screen make Main object" src="https://github.com/user-attachments/assets/b0d66b1c-efa6-453a-a32d-6b2df5442551" /><br>

6. **Run the Main class:**<br>
If you run your Main class the Engine will start a test panel so you know you have installed it correctly.<br>
- **Right-click your Main class** > **Run 'Main.main()'**<br>
This will run the `main()` method in your Main class. Because called the `start()` method of EJGEngine the engine will start the test panel.<br>

> [!CAUTION]
> If you are using **macOS** you have to run the [JVM](https://nl.wikipedia.org/wiki/Java_Virtual_Machine) (Java Virtual Machine) with: `-XstartOnFirstThread`.<br>
> Add a new run configuration to IntelliJ:
> - **Run** > **Edit Configurations** > **Add new configuration** > **Application**<br>
> 
> - **Modify options** > **Add VM options**<br>
> 
> Put in the values, for example:<br>
> <img width="500" alt="screen mac vm option" src="https://github.com/user-attachments/assets/d0489680-9abf-41ef-9d9a-29d0bc866ae1" /><br>

If you are running your application the following window will appear:<br>
<img width="500" alt="screen test panel" src="https://github.com/user-attachments/assets/fdd0eea4-415a-4b05-a324-969704775b8c" /><br>
You have added EJGEngine correctly!<br>

## Next step:
- [Create your own Panel](https://github.com/ColleBoll/EJGEngine/wiki/Panels)