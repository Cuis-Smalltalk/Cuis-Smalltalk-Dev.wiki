**CAVEAT**. This recipe supposes you are running Cuis in Linux.

To run external processes in Cuis you always need to load a few an external packages, let's do it now. 

```
Feature require: 'OSProcess'. 
Feature require: 'CommandShell'. 
```

**Problem-1**. I want to know how much free space you still have in the disk.

**Solution**. Easy done, once I know from the Linux shell you can get that information with `df -h`.

```
p _ PipeableOSProcess command: 'df -h'. 
out _ p output . 
```

TODO. 
* Show output 
* Show pid 

--------
NM 7-Aug-2021. Cuis version. Cuis5.0-4738.


