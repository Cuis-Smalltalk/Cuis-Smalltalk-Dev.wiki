**CAVEAT**. This recipe has been cooked in **Linux**. It may work in the Mac. It will not work as it is in Windows.

To run external processes in Cuis with ease you need to load these external packages, let's do it now. 

```smalltalk
Feature require: 'OSProcess'. 
Feature require: 'CommandShell'. 
```

**Problem-1**. I want to know how much free space I still have in my disks.

**Solution**. Easy done, once I know from the Linux shell I can get that information with `df -h`.

```smalltalk
p _ PipeableOSProcess command: 'df -h'. 
out _ p output .                 " store the output somewhere, you can do it only once. "
p processProxy pid.              "=> 112011 "
p processProxy  exitStatus.      "=> 0 "
out.                             "Ctrl+p, see the output" 
"=>  
'Filesystem                          Size  Used Avail Use% Mounted on
udev                                5.1G     0  5.1G   0% /dev
tmpfs                               1.1G   18M  1.1G   2% /run
/dev/sda2                            93G   80G  8.1G  91% /
tmpfs                               5.2G  745M  4.4G  15% /dev/shm
tmpfs                               5.0M  4.0K  5.0M   1% /run/lock
tmpfs                               5.2G     0  5.2G   0% /sys/fs/cgroup
/dev/sda1                           511M  3.3M  508M   1% /boot/efi
//nas.borghi.lan/sambaDisk/DiscoS/  5.5T  3.8T  1.7T  70% /mnt/discoR
//backup.borghi.lan/backupDisk/      22T  7.1T   15T  34% /mnt/discoBackup
tmpfs                               1.1G   28K  1.1G   1% /run/user/1000
vmhgfs-fuse                         1.9T  588G  1.3T  32% /mnt/macos
vmhgfs-fuse                         1.9T  588G  1.3T  32% /mnt/dropbox
' "
```

**Exercise-1**. Get your Linux kernel version. Google around to discover the appropriate shell command.

**Exercise-2**. Inspect the content of variable `p`, you will see other interesting stuff there.


--------
NM 15-Aug-2021. Cuis version. Cuis5.0-4738.


