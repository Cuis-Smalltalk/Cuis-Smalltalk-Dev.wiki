

**CAVEAT**. This recipe has been cooked in **Linux**. It may work in the Mac. It will not work as it is in Windows.

**CAVEAT-2**. There are 2 ways to run external commands. Using `OSProcess` which is a included in Cuis, or using `CommandShell` which is an external library. `OSProcess` is more general but it more difficult to use. I will give here some snippets using both of them, the reader will decide what suit best his needs. 

**CAVEAT-3**. If you run your external command synchronously your code will be easier to read but ... TODO

**CAVEAT-4**. When you run external commands you must be **extremely cautious** to these things:
* If you pass pathnames they should be quoted or a white space can bring you unexpected results.
* In Smalltalk we write strings with `'...'` and in the Bash shell the same character is used
for quoting without interpolation, you will soon discover escaping your command can be not trivial.
* Given the previous points I would reccomend never to run `rm` or any destructive command. Mistakes and the
unexpected do happen.
* If part of your input to she shell command is taken from a user input form (e.g. a web page)
consider bad guys exist and they try to inject executable code in the forms, just for fun. Imagine this, you asked the user to give you a mail address and you would like to give that string to the `mail` command. But the user instead wrote `$(cd ; rm -rf *)`, say goodbye to your home directory.
 
