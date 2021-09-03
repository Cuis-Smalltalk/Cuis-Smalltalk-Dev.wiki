
Sometimes it is useful to make a number that represents string. This is usually called an *hash*, 
one of its properties is that if you change the string a tiny bit the hash number
becomes quite different.

```smalltalk
'Hello world' hash.    "=> 136137888 "
```

**Exercise**. Try to hash 'Hello World' and see how much different it is.

**Exercise**. Explore the *Cryptography-DigitalSignatures* package for another implementation of the hashing function.

-----
Dr. Nicola Mingotti last update this on 3-Sep-2021. Tested in Cuis-5.0-4815.image