# Creating Actions

This program is based on custom actions that we'll create right now.

In order to create Actions, you need to know the basics of The C# Programming Language.

If you don't know C#, DON'T LEAVE YET, i'll guide you.

First of all, complete [this short guide](https://docs.microsoft.com/en-us/dotnet/csharp/getting-started/) from Microsoft itself. It's very easy to follow and will get you started.

Now, create a new C# project, but this time choose a DLL Project. Name it `CustomActions`

Rename the `Class1.cs` file to `Actions.cs` and say yes to rename all the references.

We'll edit the class `Actions`.

Change `class Actions` into `public static class Actions`. This way, the class can be reached by ButtonsController.

Now let's create our first static method, `Initialize()`

Like this:

```cs
public static void Initialize()
{

}
```
This method gets called each time the program starts. You can add whatever code you want.

Pro Tip! If you plan to do very long tasks in the `Initialize` method, consider running it in a separate thread because otherwise you'll end up making the start time much longer!

Now let's create the method that will be called each time a command is sent.

Like this:

```cs
public static void ExecuteCommands(byte code) 
{

}
```
This method has a `byte` parameter. This is the number of the command 0-255.
You can add whatever code you want to this method. Use some simple logic (like a `switch` statement) to check what command has been sent.

Now, let's create the last method, that will be called when the application is closing.

```cs
public static void Exit()
{

}
```
You can add whatever code you want, but be careful because the app may close while it is running. (so keep the code nice and clean)

You're done!
Now compile the dll and copy it in the same directory as the executable and make sure that its name is `CustomActions.dll`