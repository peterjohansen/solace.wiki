# Getting started
There are primarily three ways to use the library.

## Using the Window
The window is a text-based user interface that receives input from the user by listening for it. This means that the user can enter input at all times (by default).

To use the window, create a new instance of (or extend) the [Window]-class:

```java
Window window = new Window();
window.setInputListener(input -> {
    window.println("> " + input);
});
window.println("You can now enter input below:");
window.println();
```

If you choose to extend the class, you can override `Window.processInput(Object)` instead of setting an input listener.

## Using the Console
The console is a text-based user interface the receives input from the user by polling. This means that the user can only enter input when the program requests it and that execution will halt until acceptable input has been submitted.

To use the console, create a new instance of (or extend) the [Console]-class:

```java
Console console = new Console();
console.println("What is your name?");
String name = console.nextString();
console.println("Hello, " + name + ".");
```

## Implementing ConsoleProgram
A console program is another way of [using the console](#Using the Console). The console program interface specifies that a class can be executed in a console.

To create and run a console program, implement the [ConsoleProgram]-interface and launch it using the [SolaceApplication]-class:

```java
SolaceApplication.launch(console -> {
    console.println("What is your name?");
    String name = console.nextString();
    console.println("Hello, " + name + ".");
});
```

or

```java
public class MyProgram implements ConsoleProgram {
    public static void main(String[] args) {
        SolaceApplication.launch(MyProgram.class);
    }

    @Override
    public void run(Console console) {
        console.println("What is your name?");
        String name = console.nextString();
        console.println("Hello, " + name + ".");
    }
}
```

# Output
Both the [Window] and [Console] can receive output as text in the same way:

```java
Console console = new Console();
console.print("I'm a sentence. ");
console.println("I'm a sentence followed by a new line.");
console.println();
console.printf("I'm a %s sentence.\n", "formatted");
```

[Console]: https://github.com/peterjohansen/solace/blob/master/src/main/java/com/actram/solace/Console.java
[ConsoleProgram]: https://github.com/peterjohansen/solace/blob/master/src/main/java/com/actram/solace/ConsoleProgram.java
[SolaceApplication]: https://github.com/peterjohansen/solace/blob/master/src/main/java/com/actram/solace/SolaceApplication.java
[Window]: https://github.com/peterjohansen/solace/blob/master/src/main/java/com/actram/solace/Window.java