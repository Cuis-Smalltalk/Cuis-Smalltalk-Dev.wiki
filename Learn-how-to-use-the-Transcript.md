Let's go by step
* What is the most frequent command you ever type in a typical programming language? **printf** or one of its equivalent like **cout**, **format**, **puts**, **console.log** etc. Sure they are. It is the only (canonical) way you can see debug info while your program is running.  
* In Smalltalk, you can survive a little without the **print** because Smalltalk let you live inspect and modify your code while it is running, and often this provides much better view on the data than a brutal *print*. But in the end, you will need to print out long strings sooner or later and the inspector/explorer will not help you there.
* What is the equivalent in Cuis-Smalltalk ? Well, you open a **Transcript** windows with WorldClick -> Open -> Transcript, and then, from the Workspace you type. 
```
Transcript log: 'Hello world!'.
```
and voilà, you get it:
XXX
* Now, there are a few problems, try to load some larger text, say the first 2000 digits of Pi. you get this:
XXX PIC 
this is really not what you were looking for.
* Besides the missing **wrapping**, the Transcript by default also misses **history** and you can't **copy** chunk of text from it. Would that be useful? Try to parse a webpage content then you will be convinved it is really important to be able to see properly long strings.
* Here is the solution, just click 