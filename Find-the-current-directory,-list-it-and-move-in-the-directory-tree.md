**CAVEAT**. This recipe is cooked in a Linux system. In a different OS pathnames can look different.

* Where are we? What is the *current working directory* ?
```
DirectoryEntry currentDirectory .      "=> /home/p/prog/smalltalk "
```
This means that if I now ask Cuis to write a file telling it a *relative pathname* e.g. `myTest.txt` it will be written
into `/home/p/prog/smalltalk/myTest.txt`. 

* For Cuis it is important to know the position of the image and the VM
```
DirectoryEntry smalltalkImageDirectory. 		
DirectoryEntry vmDirectory.				
```

* Let's move one directory up in the tree, that is we want to go to `/home/p/prog`
```
DirectoryEntry currentDirectory parent.   
```

* Let's see what is inside a certain directory, say it is my home '/home/p/'
```
'/home/p' asDirectoryEntry children.
```

* Let's see only the directories inside `/var/log`
```
'/var/log' asDirectoryEntry directories . 
```





---------
NM on 11-Aug-2021. Tested in Cuis5.0-4738.image.