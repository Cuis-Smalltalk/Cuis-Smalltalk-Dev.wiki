Here I list several useful procedure related to randomness

### Naive approach 

* Get a random number between **1** and **10**.
```
10 atRandom      "=> 8 "
```

* Get a random float between **[0,1[** 
```smalltalk
Random next. " 0.3395170491838441 "
```

* Get a random element from a list 
```smalltalk
#(123 'a' 'hello' 51) atRandom .    "=> 'hello' "
```

* Shuffle a list of elements 
```smalltalk
#(123 'a' 'hello' 51) shuffled . " #('hello' 'a' 51 123) "
``` 

### Let's get a bit more sophisticated 



