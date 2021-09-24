### Example-1. Unzip a `*.zip` file representing a directory
```smalltalk
zipFile _ '/home/p/download/testDir.zip'.
ZipArchive new readFrom:  zipFile ; extractAllTo: '/home/p/download/testDir' asDirectoryEntry .
```