### Current Version is V.0.0.4

For language rules, go to the rules page found here

Command List:

[`setpre`](#setpre) - Sets the prefix for the scripts input.

[`startsay`](#startsay) - Outputs text when program first starts.

[`say`](#say) - Outputs text when called on.

[`newdata`](#newdata) - Creates a new data.

[`startdata`](#startdata) - Creates a new data, and then sets the data a value.

[`setdata`](#setdata) - Sets the value of a data that has been created earlier.

[`command`](#command) - Creates a text command, which if the user inputs the same exact text, then something happens.

[`none`](#none) - When the user types in nothing that matches a [command](#command).

[`if`](#if) - Creates an if statement, kind of like [command](#command).

[`eif`](#eif) - Makes an else if.

[`else`](#else) - Makes an else.

[`then`](#then) - Then is used when a special event or an [if](#if) statement is called.

[`end`](#end) - End is used to tell the program to end the [`then`](#then) statement, and return the program back to normal.

# setpre
###### Added V.0.0.2
Sets the prefix for input. Whenever the user types something into the script, it'll always show the prefix first, then whatever the user types.
```
setpre
test >
```
Now the script will show `test > ` then the user text. You can use it to show the name of the program, or almost anything else you want it to show.

# startsay
###### Added V.0.0.1
Startsay is a basic command. It is what the program outputs when it first starts.
```
startsay
Hello World!
```
Result `Hello World!`

# say
###### Added V.0.0.2
Say is different than [startsay](#startsay). Startsay only happens when the program first starts, the say command happens when called on (ex: called in [if](#if) statement).
```
say
"Hello Guys!"
```
Result `Hello Guys!`
It is important that the line under is in quotes, or else it'll think that you are trying to output [data](#newdata). You can do data, but you'll have to do `"Hello" + [dataname]` (replace the brackets with the name of the data).

# newdata
###### Added V.0.0.2
Newdata creates a data. A data is data that the script remembers. If you want to make a new one and then give it a value see [`startdata`](#startdata) To declare a data, say
```
newdata
[name]
```
Every time you use this data, you say the name of the to output the stored data. Example is show at [say](#say).

# startdata
###### Added V.0.0.4
Creates a new data and then gives it a value.
```
startdata
[name]
[value]
```

# setdata
###### Added V.0.0.2
Set the value of data created earlier.
```
Setdata
[name]
[value]
```
If you want to change the value, you can simply use this command. This only works if the data was made earlier.

# command
###### Added V.0.0.2
Creates a user command. An event happens if the user says the exact same thing. You'll need to say [`then`](#then) to tell the program to do the next few lines only when the command is called and then say [`end`](#end).
```
command
[text or data]
````
_**Note:**_ Using this without quotes will use a data, while using with quotes will just use the text given.
# none
###### Added V.0.0.4
When the user says something that doesn't match a (command)[#command].
```
none
then
say
"You didn't say a command"
end
```
Result: `You didn't say a command`, when I didn't say a command.

# if
###### Added V.0.0.4
Creates an if statement. You can do anything like if a data equals 4.

```
if
[dataname]
==
4
then
```
Will check if the data is equal to 4 (if you want to see if it equals text, the text needs to be in quotes). Needs to have [`then`](#then) and [`end`](#end).

# eif
###### Added V.0.0.4
Works like [if](#if), but only does it if the if statement isn't true. It can be called endless times.
```
eif
[dataname]
==
5
then
```
# else
###### Added V.0.0.4
If all the other [if](#if) and [eif](#eif) statements don't work, then it'll do this one.
```
else
then
```
# then
###### Added V.0.0.2
Used to tell the program that everything between the `then` and [`end`](#end) commands are going to happen only when the special event happens.
```
then
```

# end
###### Added v.0.0.2
Used to tell the program that everything between the [`then`](#then) and `end` commands are going to happen only when the special event happens.
```
end
```