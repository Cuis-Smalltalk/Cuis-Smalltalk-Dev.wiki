**Problem**. Having to deal with a configuration file to run Cuis is a bit boring. It is easier if the configuration is embedded in the startup script. 

### Solution-1
* This comes from a BeableBone-AI
* There is only one non-nice thing, I quoted the Smalltalk code string with $" which has 2 inconvienences:
  * This tells Bash to do string interpolation, dangerous, since $$ is a useful character in Smalltalk
  * If we have some comments in the file we need to escape their $" character
* **TODO**. Redo this code quoting the Smalltalk code using sh HERE-DOC strings 
```
#!/bin/sh

./sqcogspur32linuxhtRPi/squeak Cuis-Smalltalk-Dev/Cuis5.0-4885-32.image -d "

\"-] suggested by Hilaire on the mailing list. 
     without this the existing morph on boot do not get cancelled.
\"
self runningWorld doOneCycle.


\"-] get rid of all the morph except taskbar \"
list _ UISupervisor ui submorphs.
list do: [ :x | x delete ] .


Preferences standardFonts.
Preferences disable: #checkLostChangesOnStartUp. 
Preferences disable: #askConfirmationOnQuit. 
Utilities setAuthorName: 'Nicola Mingotti' initials: 'NM'.

\".To avoid aving a lot of log files   \"
Preferences disable: #autoNumberUserChanges.
Preferences disable: #logDebuggerStackToFile.

\"-] open a Workspace \"
Workspace openWorkspace. 

"
```