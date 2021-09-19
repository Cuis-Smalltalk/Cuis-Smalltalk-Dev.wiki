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

-------
Dr. Nicola Mingotti started this page on 19-Sep-2021. I am testing CuisJS in Firefox under Linux mainly.



