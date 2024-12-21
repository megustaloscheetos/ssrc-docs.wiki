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
| double | Decimal number in between 4.9e-324 to 1.8e+308 | `3.4`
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

### Access Modifiers
In Java we use access modifiers to control access control for Objects and Classes.
| Modifier | Restriction |
| ------------- | ------------- |
| `public` | No restriction |
| `private` | Only accessible within the same class or object |

For example...
```java
public class MyClass {
   public int number = 34;
   private int anotherNumber = 46;

   public int getNum() {
      // We can use or **even return** private values inside the class!
      int added = anotherNumber + 4;
      return anotherNumber;
   }
}

// Using
MyClass object = new MyClass();

int x = object.number;
int anotherNumber = object.getNum();

// WILL NOT RUN
// WE CANNOT DO THIS. #anotherNumber is private!
int z = object.anotherNumber;
```

### (Static)s
Java is all about associations. Specifically, we can either associate things with Classes or Objects.
Classes become Objects through instantiation. `new Class();`

By default, we associate things with Objects. So, by default, we can only use things by first instantiating a Class or making it an Object.
```java
public class MyClass {
   public int numba = 44;

   public void methodA() {

   }
}

// Usage
MyClass instant = MyClass();
int num = instant.numba;
instant.methodA();

// NOT LEGAL; WILL NOT COMPILE
int num = MyClass.numba;
MyClass.methodA();
```

However, we use the `static` keyword to associate things with a Class! So, instantiation is not required!
```java
public class MyClass {
   public static int numba = 44;

   public static void methodB() {
      // Do Stuff
      numba = 2;
   }

   // If we were to change numba, that change would be reflect on all occurrences below. STATIC
}

// Usage
int num = MyClass.numba;
MyClass.methodB();

// This is possible too! Though we are using the same instance of numba. Hence, this is where "static" comes in!
MyClass instant = MyClass();
int num = instant.numba;
instant.methodB();
```

>[!NOTE]
> Statics are instantiated at the start of the program. Importantly, there is only one instance at a time that is associated with a Class!