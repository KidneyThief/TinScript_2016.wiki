=== Overview ===
In addition to being being a remote debugger, the TinQt Console also provides components that reflect the features of integrating TinScript into your development environment.  There are four important elements comprising this IDE.

=== Scheduler ===

The [[TinQt Console (Debugger)#scheduler-1|Scheduler]] lists the actively running scheduled function/method calls.
*  It will display the ID, time to execute, the object (if applicable), and the command to execute.  If you click in the checkbox under "Kill", this will stop that scheduled call, which can be useful if an error, or your iteration causes excess or duplicate schedules.
*  One thing to note, if the checkbox displays a "check", the schedule call will be executed once.  If the box is filled in with a square, then the scheduled call came from a repeat instruction.

=== Object Browser ===
The [[TinQt Console (Debugger)#object-browser-1|Object Browser]] is a tree view of the hierarchy of objects.  There are two main purposes served by the Object Browser:
*  The most obvious use, is finding or ensuring the objects are where you expect them.  For example, all objects that are parented by the '''GameObjects''' entry in the hierarchy, are objects that will have their ::OnUpdate() method called.  If an object isn't getting updated, it could be because you forgot to add it to this group.
*  The second is heap management.  TinScript (purposefully) does not implement garbage collection.  Therefore, either an object must belong to a group (so it is destroyed at the same time), or it must be explicitly deleted.  Any object that you forgot to "manage" can easily be found displayed at the root level in the [[TinQt Console (Debugger)#object-browser-1|Object Browser]].

=== Function Assist ===
The [[TinQt Console (Debugger)#function-assist-1|Function Assist]] window serves two main purposes - you can use it to find objects (by name, or by ID), and you can use it to search for functions - either global, or methods for the specified object.
There are four components of the [[TinQt Console (Debugger)#function-assist-1|Function Assist]] window:
*  Search text entry
**  As you type, this window will search for both global functions, and object containing the partial string.
**  If you enter either a valid ID number, or a valid object's name, followed by a '.', the window will display the members and methods of the object.
***  In the screenshot below, the text string allows us to find the object '''Ship.'''' 
*  Search Results:  Object / Function / Member / Method
**  Below the Search text entry are the results of the search string in the text entry.
*** In the screenshot below, the methods for the "Ship" object are displayed, the selected method is '''Ship::OnUpdate()'''
**  If you double-click an entry, the function/method signature will be copied to the Console Input, ready to be submitted to the connected target.
*  Argument List
** To the right of the Search Results, if a function or method is selected, then the argument names and types (and the return type) are listed.
*  Method / Object Lookup Buttons
**  Method Button:  For the selected Method/Function, pressing this button will open up the [[TinQt Console (Debugger)#source-view-1|Source View]] to the file/line containing the implementation (for scripted methods/functions only, of course)
**  Object Button:  If the Search is for an object, then pressing this button will find the object in the hierarchy within the [[TinQt Console (Debugger)#object-browser-1|Object Browser]]

----

=== Screenshots ===

==== Scheduler ====
*  [[http://i.imgur.com/4GCqbXY.png]]

==== Object Browser ====
*  [[http://i.imgur.com/BtuQgks.png]]

==== Function Assist ====
*  [[http://i.imgur.com/q0YFWT5.png]]

==== Tool Palette ====
*  [[http://i.imgur.com/KiAhgMw.png]]
