# Step 1
First, we need to create the variable for the piece of the arm we want to control. "name" should be the name of the motor in the FTC Controller app. The encoder mode should also be set to `STOP_AND_RESET_ENCODER`
```java
DcMotor armMotor = hardwareMap.get(DcMotor.class, "name");
armMotor.setMode(DcMotor.RunMode.STOP_AND_RESET_ENCODER);
```

# Step 2
_Going line by line_

After the robot starts (after the `waitForStart();` method is called), you can now move the arm. Whenever you want to move the arm, the target position should be set. The target position depends on where you want the arm to be at, when the motor turns the encoder tick position also changes. For an arm this should be between 30 and 250. However, this will depend on the weight of the arm and the motor. So, the target position should be experimented with.

The encoder mode should now be set to `RUN_TO_POSITION`.

The power of the arm motor should now be set. A power of `1` usually works due to the weight of the arm however you should also experiment with this as it depends on the weight of the arm. If there is less weight and a high power, the arm will quickly move which may lead to it overshooting its intended target position.
```java
armMotor.setTargetPosition(position);
armMotor.setMode(DcMotor.RunMode.RUN_TO_POSITION);
armMotor.setPower(1);
```

# Step 3
Unless the robot is going to be performing another action while the arm is moving into position, the code should wait for the arm to reach its position otherwise the autonomous mode will stop. This can be accomplished by using the `isBusy()` method of the motor in a loop. In the loop you can do things such as send telemetry, which I recommend if you are only waiting for the arm to reach its position. However, the robot HAS to be doing something otherwise the mode will stop.

You may also use a delay with the `sleep()` method. However, I do not recommend this as we don't know when the arm will reach its position.

After the arm reaches its position, you may move another segment of the arm or use other movement.
```java
while (armMotor.isBusy()) {
    telemetry.addData("ArmPos", armMotor.getCurrentPosition());
    telemetry.update();
}

// Alternative:
sleep(milliseconds);
```

# Full Example Autonomous Code
```java
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.hardware.DcMotor;

@Autonomous
public class Arm extends LinearOpMode {
    @Override
    public void runOpMode() throws InterruptedException {
        DcMotor armMotor = hardwareMap.get(DcMotor.class, "name");
        armMotor.setMode(DcMotor.RunMode.STOP_AND_RESET_ENCODER);

        waitForStart();

        armMotor.setTargetPosition(position);
        armMotor.setMode(DcMotor.RunMode.RUN_TO_POSITION);
        armMotor.setPower(1);

        while (armMotor.isBusy()) {
            telemetry.addData("ArmPos", armMotor.getCurrentPosition());
            telemetry.update();
        }
    }

import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.hardware.DcMotor;

@Autonomous
public class Arm extends LinearOpMode {
    @Override
    public void runOpMode() throws InterruptedException {
        DcMotor armMotor = hardwareMap.get(DcMotor.class, "name");
        armMotor.setMode(DcMotor.RunMode.STOP_AND_RESET_ENCODER);

        waitForStart();

        armMotor.setTargetPosition(position);
        armMotor.setMode(DcMotor.RunMode.RUN_TO_POSITION);
        armMotor.setPower(1);

        while (armMotor.isBusy()) {
            telemetry.addData("ArmPos", armMotor.getCurrentPosition());
            telemetry.update();
        }

        //sleep(5000);
    }
}
}
```
In this example code the arm will move to its position and then immediately drop, ending the autonomous mode. If you want to see the arm hold its position, use a `sleep()` method after the while loop.