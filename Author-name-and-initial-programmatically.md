
**Problem**. Every time you make a change into Cuis code you are asked to insert your credentials. 
After a while this becomes a bit boring so you may want to script it out of your way.

**Solution**. Put this code in your startup script.

```Smalltalk
 Utilities classPool at: #AuthorName  put: 'John Wilson'.
 Utilities classPool at: #AuthorInitials put: 'JWI'. 
```

Probably in the next images we will be able to do it also as:

```Smalltalk
Utilities setAuthorName: 'John Wilson' initials: 'JWI' .
```

--------
NM on 07-Aug-2021. Current image: Cuis5.0-4738.
