Scripting feature has been added to auto call text feature. How it works? Instead of writing simple text, you use special script syntax. It begins with `S>` after which you may enter commands.

# Syntax

The rules are the following:

 - Script begins with `S>`
 - **Command** ends with **`;`**
 - Command can have **parameters** delimited with **`,`**

Simple script (the command name is fictional)

    S>command,parameter 1;

Multiple parameters and multiple commands:

    S>command,parameter 1,parameter 2;another_command;



# Commands

#Practical examples
Here's few examples I typically use:

## Call role more than once

This will call "bot adc" 3 times with 1000 millisecond (1 second) interval.

      ╔═ `s` stands for "Say" command
      ║   ╔═ This is the call text "bot adc"
      ║   ║     ╔═ Ammount of times to repeat (default 1)
      ║   ║     ║  ╔═ Milliseconds between repeats
    S>s,bot adc,3,1000

     
