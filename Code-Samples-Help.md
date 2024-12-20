# Autonomous Example

```java
import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;

@Autonomous(name = "Test Autonomous", group = "Tests")
public class TestAuto extends LinearOpMode {
    @Override
    public void runOpMode() throws InterruptedException {
        // Code in here will be run when the play button is pressed on the Driver Station
    }

    public TestAuto() {
        // You can also run code before the play button is pressed in here.
        // However, 99.9% of the time you want to initially run your code in runOpMode() because running it here can cause unforeseen consequences!
        // Code in here runs when your OpModule is loaded.
    }
}

```

# TeleOp Example

```java
@TeleOp(name = "Test TeleOp", group = "Tests")
public class TestTeleOp extends OpMode {
    @Override
    public void init() {
        // Code in here will be run ONCE when the play button is pressed on the Driver Station
        // Code that only runs once should be in here. Maybe stuff like resetting the arm position or initializing variables
    }

    @Override
    public void loop() {
        // Code here is constantly run forever until your press stop on the Driver Station
        // Code for stuff like the controllers should be in here.
    }

    public TestTeleOp() {
        // You can also run code before the play button is pressed in here.
        // However, 99.9% of the time you want to initially run your code in init() because running it here can cause unforeseen consequences!
        // Code in here runs when your OpModule is loaded.
    }
}
```

# Things to Note
* Occasionally you will notice the ```@``` symbol in front of a word in code. These are called annotations. You usually don't need to worry about ```@Override``` annotations. Just leave them alone whenever the IDE adds them. However, on top of the code class code for each Op Module you will see ```@TeleOp(name = "", group = "")``` or ```@Autonomous(name = "", group = "")```. These denote whether your module is an Autonomous or TeleOp. The ```name``` parameter is what will appear as the name for your module in the Driver Station. The ```group``` parameter is what the group the module will be in. **HOWEVER**, your modules must include either ```@Autonomous``` or ```@TeleOp``` at the top of the class code, otherwise they will not appear on the Driver Station. It is **OPTIONAL** to include the ```name``` and ```group``` parameters. If you don't include ```name```, it will just default to the name of the class.