**TO COMPLETE**

**Problem**. Unix/Linux systems are heavily based in text files. In particular, a record in a Unix file is identified by a text line, which is a character sequence ending with LineFeed. We would like to read lines from a text file, for example a log file, what is the right way to do it?

**Solution**. In the week ending Oct-22 I [NM] tried to use the `StandardFileStream>>upTo:delim` method. It was a disaster. This method does not do what we want. A new method was proposed and might enter into Cuis: `StandardFileStream>>upTo:delim:strict:true`. Take a look at the test to see how to use it. It is easy, it does what you want and it does not betray your trust. 

----------
Dr. Nicola Mingotti started this page on 22-Oct-2021.