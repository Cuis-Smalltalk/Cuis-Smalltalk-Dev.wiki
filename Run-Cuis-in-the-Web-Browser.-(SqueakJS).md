**CAVEAT**. This is very much **alpha**, don't take it for granted it will run every day ;)

* You can run Cuis in the Web browser using SqeuakJS clicking this link : [CuisJS](https://euriscom.it/smalltalk/cuis.html) 

* You can see important debugging messages in your browser developer console.

* It is not very snappy, be prepared to wait long times.

* When you load Cuis the first time it comes with only the *.image* and *.changes* . To load all the 
base Cuis directories as Documentation, Features, Core-updates etc. you need to run this.
**ATTENTION**, this is going to take about 10 minutes to complete. 

```smalltalk
Feature require: 'CuisJS'. 
CuisJS installDataDirs.
```

* If you **Save the image** you can then visit CuisJS and have it running with all files
and directories in less then 1 minute !

* This version of Cuis will be always in sync with Juan repository. If possible I will try
to check for updates every 5 minutes. 

* *CuisJS* is virtual machine is **SqueakJS** with a few primitives more (just one now). For the moment I will not try to keep
in sync with *SqueakJS* but ideally I will in the future. 

## How does it work ?

* With your browser you load a the page *cuis.html*. That  loads **jQuery** and **SqueakJS**,
then it runs *SqueakJS* passing 3 files: '*.image', '*.changes' and 'CuisJS.pck.st'.

* I added a primitive to *SqueakJS* (number **902**) to let me load text files from the server. 
The primitive calls the Javascript function **. 

* 'CuisJS.pck.st' is a helper package to collect useful functions for CuisJS.

* 'CuisJS.pck.st' knows how to load the Cuis directories as zipped + base64 encoded files.
The base64 is to let me load binary stuff as if they were text, to use the same method
to load code and data. 

* 'CuisJS.pck.st' calls, when needed the script '


## Issues

* If a new directory is added into *Cuis-Smalltalk-Dev*, or its subdirectories, this change will not be 
automatically reflected in CuisJS, because the directory structure was hardcoded in Javascript.



-------
Dr. Nicola Mingotti started this page on 19-Sep-2021. I am testing CuisJS in Firefox under Linux mainly.



