As a person who know more than one programming language you will certainly fall more then once 
on these. The important is to be aware of it. 

* `2 + 3 * 4` here is `20` not `14`. Parsing rules here are simpler than algebra, same kind of messages are 
executed strictly left to right. `+` and `*` are what we call *binary messages*, they have no special treatment 
respect to other bianry messages as `@` or `,`, `&` etc. 
* **The golden rule of parsing**. You have a Smalltalk statement and it is all about sending messages to objects.
Some messages get executed before the other according to very simple rules.
  * There are 3 kind of messages: **unary**, **binary**, **keyword**. 
  * first are executed **unary** messages,
  * then **binary** messages,
  * finally **keyword** messages.
  * Messages of the same kind (unary, binary or keyword) are executed strictly left to right.
  * You can change the evaluation order putting `(...)` around a part of code. 
    What is inside a `(...)` gets executed 
    with precedence higher than *unary* messages.   
* Every statement must end with `.` , it is compulsory as `;` in C.
*  `=` here is NOT assignment. It it **equality** testig, for assignment we use `_`.
* `==` is **identity** testing not equality. That is it does not check if two objects are equal, it checks if the
are the same. 
* **Whitespaces** are insignificant. You can put SPACE, TAB, NEWLINE wherever you wish, this does not change your code meaning, only its readability. 
* There is only one syntax for **comments**: `" .... "`. Nested comments aren't recommended. 
* There is only one syntax for **strings** literals: `' .... '`. 
  * There aren't special characters in Smalltalk strings, `\n` and the like of C trasdition have no special meaning.
   * You can go **newline** when you are typing in a string. 
   * If you need to type a `'` character inside a string write it like this `''`. 


