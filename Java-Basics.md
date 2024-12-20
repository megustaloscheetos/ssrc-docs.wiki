# Foundations

## Types

Java is a statically defined language. This means that every value (or variable) is of a certain type. This type could be anything from an `int`, `String`, or `DcMotor`.

Here are some basic types...
| Type | What it Stores | Example |
| ------------- | ------------- | ------------- |
| boolean | Yes/No, True/False | `True`, `False` |
| String | Text | `"My Text"`
| int | Full number in between -2147483648 to 2147483647 | `25` |
| long | *Long* Number in between -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 | `2121919192921` 
| DcMotor | A variable for a physical motor | `(DcMotor) hardwareMap.get("motorName")`
| Servo | A variable for a physical servo | `(Servo) hardwareMap.get("servoName")`

## Defining and Setting Variables
In Java we define variables using their **Type** and an appropriate name that we choose.
```java
// <Type> <Name>;
DcMotor motor;
int aNumber;
```

> [!NOTE]  
> All lines in Java end with a semicolon! `;`

To set a variable we use the `=` operator. The variable name (or its definition) goes on the left and the actual value we are assigning it to goes on the right.
```java
// variable (definition) = value

// Setting using a name
motor = (DcMotor) hardwareMap.get("motorName");
number = 5;

// Defining and setting a variable
DcMotor motor = (DcMotor) hardwareMap.get("motorName");
int number = 5;
```

## Foundational Structures

### Functions (methods)
To define a method, we define its return type and an appropriate name!
```java

/* 
<return type> <name> {

} 
*/

// We use `void` as a return "type" because we are returning nothing.
void doStuff() {
   DcMotor motor = (DcMotor) hardwareMap.get("motorName");
   motor.setPower(1);
}

// `int` is our return type because we are returning an `int`.
int sumStuff() {
   int a = 1;
   int b = 5;

   int mySum = a + b;
   return mySum;
}

// Using them
doStuff();
int sum = sumStuff();
```

>[!NOTE]
>`void` isn't a *real* type. It is only use in method methods.

We can also pass variables or values to methods by using **parameters**. Parameters define a type and variable name we are passing. Just like defining a variable!
```java
int addStuff(int number) {
   int c = 5;
   
   return number + c;
}

// Using
int num = 4;
int sum = addStuff(num);
int sum2 = addStuff(4);
```

>[!NOTE]
> Our parameter names and variable names DO NOT have to be the same.

### Classes
In Java, all code goes inside Classes. Classes are basically containers. They store other variables, functions (methods), etc.

> [!NOTE]
> In Java, we call functions `methods`! This is because, by nature, they are associated with Classes and Objects. We *perform methods* on Objects and Classes!

```java
public class Car {
   String text = "Hey";
   public int number = 221;

   private void start() {

   }
}
```

Classes can be instantiated to become objects. Objects are what we use in variable assignments and to perform important operations.
```java
Car coolCar = new Car();
coolCar.start();

int theCarsNumber = coolCar.number;
```