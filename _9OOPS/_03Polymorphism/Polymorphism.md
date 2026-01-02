# Java Polymorphism - Complete Guide

## What is Polymorphism?

**Polymorphism** comes from Greek words "poly" (many) and "morph" (forms), meaning "many forms". In Java, it's the ability of a single interface to represent different underlying forms (data types or classes).

**Real-world analogy:** A person can be a student, employee, son, father - same person, different roles/behaviors depending on context.

**Key Concept:** Same method name behaves differently based on the object that calls it.

## Types of Polymorphism

### 1. Compile-Time Polymorphism (Static)
- **Method Overloading**
- **Operator Overloading** (limited in Java)

### 2. Runtime Polymorphism (Dynamic)
- **Method Overriding**
- **Interface Implementation**

---

## 1. Compile-Time Polymorphism

### Method Overloading
Same method name with different parameters in the same class.

```java
class Calculator {
    // Method with 2 int parameters
    public int add(int a, int b) {
        return a + b;
    }
    
    // Method with 3 int parameters
    public int add(int a, int b, int c) {
        return a + b + c;
    }
    
    // Method with 2 double parameters
    public double add(double a, double b) {
        return a + b;
    }
    
    // Method with different parameter types
    public String add(String a, String b) {
        return a + b;
    }
}

// Usage
Calculator calc = new Calculator();
System.out.println(calc.add(5, 10));           // Calls add(int, int) → 15
System.out.println(calc.add(5, 10, 15));       // Calls add(int, int, int) → 30
System.out.println(calc.add(5.5, 10.2));       // Calls add(double, double) → 15.7
System.out.println(calc.add("Hello", "World")); // Calls add(String, String) → HelloWorld
```

#### Method Overloading Rules:
1. **Different parameter list** (number, type, or order)
2. **Same method name**
3. **Return type can be different** (but not the only difference)
4. **Access modifiers can be different**

```java
// Valid overloading examples
class Example {
    void method(int x) { }
    void method(double x) { }           // ✓ Different parameter type
    void method(int x, int y) { }       // ✓ Different number of parameters
    void method(double x, int y) { }    // ✓ Different parameter order
    int method(String x) { }            // ✓ Different parameter type + return type
}

// Invalid overloading examples
class Invalid {
    void method(int x) { }
    int method(int x) { }               // ✗ Only return type is different
}
```

---

## 2. Runtime Polymorphism

### Method Overriding
Child class provides specific implementation of a method defined in parent class.

```java
// Parent class
class Animal {
    public void makeSound() {
        System.out.println("The animal makes a sound");
    }
    
    public void sleep() {
        System.out.println("The animal sleeps");
    }
}

// Child classes
class Dog extends Animal {
    @Override
    public void makeSound() {
        System.out.println("The dog barks: Woof! Woof!");
    }
}

class Cat extends Animal {
    @Override
    public void makeSound() {
        System.out.println("The cat meows: Meow!");
    }
}

class Bird extends Animal {
    @Override
    public void makeSound() {
        System.out.println("The bird chirps: Tweet!");
    }
}
```

### Dynamic Method Dispatch
The JVM determines which method to call at runtime based on the actual object type.

```java
public class PolymorphismDemo {
    public static void main(String[] args) {
        // Reference type is Animal, but object type varies
        Animal animal1 = new Dog();    // Upcasting
        Animal animal2 = new Cat();    // Upcasting  
        Animal animal3 = new Bird();   // Upcasting
        Animal animal4 = new Animal(); // Direct instantiation
        
        // Same method call, different behaviors
        animal1.makeSound(); // Output: The dog barks: Woof! Woof!
        animal2.makeSound(); // Output: The cat meows: Meow!
        animal3.makeSound(); // Output: The bird chirps: Tweet!
        animal4.makeSound(); // Output: The animal makes a sound
        
        // All objects have access to parent methods
        animal1.sleep(); // Output: The animal sleeps
        animal2.sleep(); // Output: The animal sleeps
    }
}
```

**Explanation:** At compile time, Java knows `animal1` is of type `Animal`. At runtime, JVM checks the actual object type (`Dog`) and calls the overridden method.

---

## Polymorphism with Arrays

```java
public class AnimalShelter {
    public static void main(String[] args) {
        // Array of Animal references holding different object types
        Animal[] animals = {
            new Dog(),
            new Cat(), 
            new Bird(),
            new Dog(),
            new Cat()
        };
        
        // Polymorphic behavior in loop
        System.out.println("Animal sounds in the shelter:");
        for (Animal animal : animals) {
            animal.makeSound(); // Different output for each animal type
        }
        
        // Method that accepts any Animal type
        feedAllAnimals(animals);
    }
    
    // Polymorphic method parameter
    public static void feedAllAnimals(Animal[] animals) {
        for (Animal animal : animals) {
            System.out.println("Feeding the animal...");
            animal.sleep(); // Common behavior for all animals
        }
    }
}
```

---

## Polymorphism with Interfaces

Interfaces provide the ultimate form of polymorphism - multiple unrelated classes can implement the same interface.

```java
// Interface definition
interface Drawable {
    void draw();
    void resize(double factor);
}

// Different classes implementing the same interface
class Circle implements Drawable {
    private double radius;
    
    public Circle(double radius) { this.radius = radius; }
    
    @Override
    public void draw() {
        System.out.println("Drawing a circle with radius: " + radius);
    }
    
    @Override
    public void resize(double factor) {
        radius *= factor;
        System.out.println("Circle resized. New radius: " + radius);
    }
}

class Rectangle implements Drawable {
    private double width, height;
    
    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing a rectangle: " + width + "x" + height);
    }
    
    @Override
    public void resize(double factor) {
        width *= factor;
        height *= factor;
        System.out.println("Rectangle resized. New dimensions: " + width + "x" + height);
    }
}

class Triangle implements Drawable {
    private double base, height;
    
    public Triangle(double base, double height) {
        this.base = base;
        this.height = height;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing a triangle with base: " + base + " and height: " + height);
    }
    
    @Override
    public void resize(double factor) {
        base *= factor;
        height *= factor;
        System.out.println("Triangle resized. New base: " + base + ", height: " + height);
    }
}
```

### Using Interface Polymorphism

```java
public class DrawingApp {
    public static void main(String[] args) {
        // Array of Drawable references
        Drawable[] shapes = {
            new Circle(5.0),
            new Rectangle(10.0, 8.0),
            new Triangle(6.0, 4.0),
            new Circle(3.0)
        };
        
        // Polymorphic behavior
        System.out.println("Drawing all shapes:");
        for (Drawable shape : shapes) {
            shape.draw();      // Different implementation for each shape
            shape.resize(1.5); // Different resizing logic for each shape
            shape.draw();      // Draw again to see the changes
            System.out.println("---");
        }
        
        // Polymorphic method calls
        processShape(new Circle(7.0));
        processShape(new Rectangle(5.0, 3.0));
    }
    
    // Method accepting any Drawable object
    public static void processShape(Drawable shape) {
        System.out.println("Processing a shape:");
        shape.draw();
        shape.resize(2.0);
        shape.draw();
    }
}
```

---

## Advanced Polymorphism Example

```java
// Abstract base class
abstract class Vehicle {
    protected String brand;
    protected double speed;
    
    public Vehicle(String brand) {
        this.brand = brand;
        this.speed = 0.0;
    }
    
    // Abstract method - must be implemented by subclasses
    public abstract void accelerate();
    
    // Abstract method
    public abstract void brake();
    
    // Concrete method - can be overridden
    public void displayInfo() {
        System.out.println("Brand: " + brand + ", Speed: " + speed + " km/h");
    }
    
    // Final method - cannot be overridden
    public final void honk() {
        System.out.println("Beep! Beep!");
    }
}

// Interface for additional capabilities
interface Flyable {
    void takeOff();
    void land();
}

// Concrete implementations
class Car extends Vehicle {
    private int gears;
    
    public Car(String brand, int gears) {
        super(brand);
        this.gears = gears;
    }
    
    @Override
    public void accelerate() {
        speed += 10;
        System.out.println(brand + " car accelerating. Current speed: " + speed + " km/h");
    }
    
    @Override
    public void brake() {
        speed = Math.max(0, speed - 15);
        System.out.println(brand + " car braking. Current speed: " + speed + " km/h");
    }
}

class Bike extends Vehicle {
    private boolean hasElectricMotor;
    
    public Bike(String brand, boolean hasElectricMotor) {
        super(brand);
        this.hasElectricMotor = hasElectricMotor;
    }
    
    @Override
    public void accelerate() {
        speed += hasElectricMotor ? 8 : 5;
        System.out.println(brand + " bike accelerating. Current speed: " + speed + " km/h");
    }
    
    @Override
    public void brake() {
        speed = Math.max(0, speed - 10);
        System.out.println(brand + " bike braking. Current speed: " + speed + " km/h");
    }
}

// Multiple inheritance through interface
class Helicopter extends Vehicle implements Flyable {
    private double altitude;
    
    public Helicopter(String brand) {
        super(brand);
        this.altitude = 0.0;
    }
    
    @Override
    public void accelerate() {
        speed += 20;
        System.out.println(brand + " helicopter accelerating. Current speed: " + speed + " km/h");
    }
    
    @Override
    public void brake() {
        speed = Math.max(0, speed - 25);
        System.out.println(brand + " helicopter decelerating. Current speed: " + speed + " km/h");
    }
    
    @Override
    public void takeOff() {
        altitude = 100.0;
        System.out.println(brand + " helicopter taking off. Altitude: " + altitude + " meters");
    }
    
    @Override
    public void land() {
        altitude = 0.0;
        speed = 0.0;
        System.out.println(brand + " helicopter landing. Back on ground.");
    }
}
```

### Comprehensive Polymorphism Demo

```java
public class VehicleDemo {
    public static void main(String[] args) {
        // Array of Vehicle references with different object types
        Vehicle[] vehicles = {
            new Car("Toyota", 6),
            new Bike("Yamaha", true),
            new Helicopter("Boeing"),
            new Car("BMW", 8),
            new Bike("Trek", false)
        };
        
        System.out.println("=== POLYMORPHIC VEHICLE OPERATIONS ===");
        
        // Polymorphic method calls
        for (Vehicle vehicle : vehicles) {
            System.out.println("\n--- Testing " + vehicle.getClass().getSimpleName() + " ---");
            
            vehicle.displayInfo();    // May be overridden
            vehicle.accelerate();     // Different for each vehicle type
            vehicle.accelerate();     // Called twice to increase speed
            vehicle.displayInfo();    // Show updated speed
            vehicle.brake();          // Different braking for each type
            vehicle.honk();           // Final method - same for all
            
            // Check if vehicle can fly
            if (vehicle instanceof Flyable) {
                System.out.println("This vehicle can fly!");
                Flyable flyingVehicle = (Flyable) vehicle;
                flyingVehicle.takeOff();
                flyingVehicle.land();
            }
        }
        
        // Method overloading demonstration
        System.out.println("\n=== METHOD OVERLOADING DEMO ===");
        performMaintenance(vehicles[0]);                    // Vehicle version
        performMaintenance((Car) vehicles[0]);              // Car-specific version
        performMaintenance(vehicles[0], "Oil Change");      // Vehicle with service type
    }
    
    // Overloaded methods
    public static void performMaintenance(Vehicle vehicle) {
        System.out.println("Performing basic maintenance on " + vehicle.brand);
    }
    
    public static void performMaintenance(Car car) {
        System.out.println("Performing car-specific maintenance on " + car.brand + " (checking transmission)");
    }
    
    public static void performMaintenance(Vehicle vehicle, String serviceType) {
        System.out.println("Performing " + serviceType + " on " + vehicle.brand);
    }
}
```

---

## Key Benefits of Polymorphism

1. **Code Reusability**: Write once, use with multiple types
2. **Flexibility**: Easy to add new types without changing existing code
3. **Maintainability**: Changes to specific implementations don't affect client code
4. **Abstraction**: Client code doesn't need to know specific types

## Important Rules and Concepts

### Method Overriding Rules:
1. Method signature must be identical
2. Access modifier can be same or more accessible
3. Return type must be same or subtype (covariant return)
4. Cannot override `static`, `final`, or `private` methods
5. Cannot reduce visibility

### Runtime vs Compile-time:
- **Compile-time**: Method overloading (which method to call decided at compilation)
- **Runtime**: Method overriding (which method to call decided during execution)

### `instanceof` Operator:
```java
Vehicle vehicle = new Car("Honda", 5);

if (vehicle instanceof Car) {
    Car car = (Car) vehicle;  // Safe casting
    // Use car-specific methods
}

if (vehicle instanceof Flyable) {
    Flyable flyable = (Flyable) vehicle;
    flyable.takeOff();
}
```

## Summary

Polymorphism is one of the four pillars of OOP (along with Encapsulation, Inheritance, and Abstraction). It allows objects of different types to be treated uniformly through a common interface, making code more flexible, maintainable, and extensible. Whether through method overloading, method overriding, or interface implementation, polymorphism enables elegant solutions to complex programming problems.