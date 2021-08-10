**Problem**. Suppose you defined a Class, say **User**, and suppose this class contains the instance variables `name`, `id`, `password`. When you create a new User object, it will print itself as `aUser`. This might be ok, but suppose it is usefull for you to always see `id`. What to do?

**Solution**. In the User object define the method `printOn:`. Watch how it is defined on the class `Object` and change it a bit, for example as:
```
printOn: arg1
	|str|
	str _ ((self class name withArticle) , '-', self id asString).
	arg1 nextPutAll: str.
```

Voila, now if you print a user you will see something like `aUser-2132`. This very practical when you are listing several user objects, for the example in the inspector. 

--------
NM 10-Aug-2021. Tested Cuis5.0-4738.image
