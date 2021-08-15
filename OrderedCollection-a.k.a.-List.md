If you come from other programming languages as Python, Ruby, Lisp etc. you will be familiar
with the concept of a **List**. A wonderful data structure where you can add and remove stuff
of very different kind. The nearest class we have in Cuis for that is the **OrderedCollection**.

1. Make an ordered collection way-1
```smalltalk
oc1 _ OrderedCollection new.  "=>  an OrderedCollection() "
```
2. Put some data into the OrderedCollection
```smalltalk
oc1 add: 1.
oc1 add: 'foo bar'. 
oc2 _ OrderedCollection new. 
oc2 add: 'tizio' . oc2 add: 'caio'. oc2 add: 'sempronio'. 
oc1 add: oc2. 
oc1         "=> an OrderedCollection(1 'foo bar' an OrderedCollection('tizio' 'caio' 'sempronio')) "
```
3. Explore what is inside `oc1`, the print is really ugly, leverage Smalltalk power.
```smalltalk
oc1 explore. 
```

