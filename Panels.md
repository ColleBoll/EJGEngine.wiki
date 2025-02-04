# What is a Panel?
EJGEngine uses Panels within a window. When you start your application, EJGEngine will open a Window. Within the window you can display panels. You can have panels like: `menu` or `game`. And you can switch between these panels. The window at its own can not show or display text and textures. A panel can!

So, you want to make your own Panel where you can display things on. To follow this guide you make sure you have the EJGEngine dependency installed and you have done the [Starting with EJGEngine](https://github.com/ColleBoll/EJGEngine/wiki/Starting-with-EJGEngine) guide. If you have done that, you are good to go!<br><br>

## Adding a Panel - IntelliJ IDEA
You have a project with a Main class extended to EJGEngine. If you run the Main class it will open the test panel. But you want to make your own panel.<br>

1. **Create a Panel class:**<br>
- **Right-click root directory, my case: `me.collebol`** > **New** > **Java Class**<br>
Give the class a name like: `MyPanel`.
> [!NOTE]
> Start a class name always with a capital letter!<br>
> ✅ MyPanel<br>
> ❌ mypanel

2. **Extend the Panel class:**<br>
To get the panel methods you have to extend your panel to the EJGEngine Panel.<br>
Make sure to import the right class: `org.collebol.gui.Panel`.<br>
<img width="500" alt="screen import panel" src="https://github.com/user-attachments/assets/e23349e6-ae67-4e16-a198-e7253efb1518" /><br>

3. **Implement methods:**<br>
The line where you have extended to Panel is red underlined.<br>
You have to implement the methods of the Panel class.<br>
- **Hold your mouse above the red line** > **Click: implement methods** > **Select everything** > **Click: OK**<br>

> [!NOTE]
> When you implemented the methods there will be added 2 methods:<br>
> `update()` and `paint()`.<br>
> **Update method:** This method will be used to update data before it will be painted on the screen.<br>
> **Paint method:** This method will be used to display (paint) the textures etc. on your panel.

4. **Create a contructor:**<br>
You still will see a red line. This is because we have to make a constuctor.<br>
This is necessary because when we want to make our `MyPanel` as object we have to give some data with it, like the instance of our Main class.<br>
Add the following code within your class:<br>
```java
public MyPanel(EJGEngine e) {
    super(1, e);
}
```
`MyPanel` is the name of the class. If you use a different name, change it to yours.<br>
The `1` between the parentheses (`super(1, e)`) represents a ID of your panel. So if you want to make a second Panel, change the index ( ID ) to 2.

5. **Register and set your panel:**<br>
Go to your Main class and yo to the `register()` method.
Write the following code:
```java
MyPanel myPanel = new MyPanel(this); //Create a object out of the panel class.
getWindow().registerPanel(myPanel); //Register the panel in the window.
getWindow().setPanel(1); //Display the panel: 1 = ID we gave the panel.
```
Now you have something like this:<br>
<img width="500" alt="screen register panel" src="https://github.com/user-attachments/assets/f84c8017-8e75-4ae9-94fe-ecc05eb4923a" /><br>

6. **Run your application:**<br>
- **Right-click Main class** > **Run 'Main'**<br>
There will open a window with a clean (black) panel:<br>
<img width="500" alt="screen clean panel" src="https://github.com/user-attachments/assets/5a15b822-58f5-41ee-ada4-a15aaedde6ab" /><br>
You have successfully implemented your own panel!
