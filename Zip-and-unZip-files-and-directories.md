
You need to ensure you have loaded the appropriate package, then you can follow the examples below.
```smalltalk
Feature require: 'Compression'. 
```

### Example-1. Unzip a `*.zip` file representing a directory
```smalltalk
zipFile _ '/home/p/download/testDir.zip'.
ZipArchive new readFrom:  zipFile ; extractAllTo: '/home/p/download/testDir' asDirectoryEntry .
```