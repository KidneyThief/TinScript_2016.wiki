In order to begin exploring the workflow provided by TinScript, you will need to set up an environment.  The simplest is the [[TinConsole Demo|TinConsole Demo]], which provides a simple command shell for issuing commands, and displaying the output.

==== Hello, world! ====

Let's begin our initial introduction with learning how to print "Hello, world!".  Assuming you have a TinScript environment set up, as suggested above, issue the command:
*  '''''Print("Hello, world!");'''''
Hopefully you'll see the output displayed to the console.  The next step is to create a script containing this command.
*  From your executable directory (by default, the directory containing TinConsole.sln), use a text editor (Sublime Text, notepad++, etc...) to create the file "MyScript.ts". 
*  Add the command '''''Print("Hello, world!");''''' and save the file.
*  Switch back to the TinScript console, and execute the command '''''Exec("MyScript.ts");'''''