**CAVEAT**. This recipe has been cooked in **Linux**. It may work in the Mac. It will not work as it is in Windows.

**CAVEAT-2**. There are 2 ways to run external commands. Using `OSProcess` which is a included in Cuis, or using `CommandShell` which is an external library. `OSProcess` is more general but it more difficult to use. I will give here some snippets using both of them, the reader will decide what suit best his needs. 

**CAVEAT-3**. If you run your external command synchronously your code will be easier to read but ... TODO

**CAVEAT-4**. When you run external commands you must be **extremely cautious** to these things:
* If you pass pathnames they should be quoted or a white space can bring you unexpected results.
* In Smalltalk we write strings with `'...'` and in the Bash shell the same character is used
for quoting without interpolation, you will soon discover escaping your command can be not trivial.
* Given the previous points I would reccomend never to run `rm` or any destructive command. Mistakes and the
unexpected do happen.
* If part of your input to she shell command is taken from a user input form (e.g. a web page)
consider bad guys exist and they try to inject executable code in the forms, just for fun. Imagine this, you asked the user to give you a mail address and you would like to give that string to the `mail` command. But the user instead wrote `$(cd ; rm -rf *)`, say goodbye to your home directory.
 

## With `OSProcess` 

### Run a command to get the output, no input, sync
Get the current date using Linux `date` command.

```smalltalk
d _ Delay forMilliseconds: 50.
in _ nil.
out _ '/tmp/test.out' asFileEntry forceWriteStream .
err _  '/tmp/test.err' asFileEntry forceWriteStream .
proc _ UnixProcess forkJob: '/usr/bin/date' 
                              arguments: nil environment: nil 
 			      descriptors: {in. out. err.}.
[proc runState == #complete] whileFalse: [d wait].				
proc pid.
oExit _ proc 	exitStatus . 		
oOut _ out contents. 
oErr _ err contents. 			
{in. out. err} do: [ :f | f ifNotNil: [ f close ] ].
'exitCode: {1}, output: {2}' format: {oExit. oOut withBlanksTrimmed .}

"=> 'exitCode: 0, output: Tue 14 Sep 16:23:10 CEST 2021' "
```

### Run a command through the shell to get the output, no input, sync 
Get the first 3 lines of output of `ls` in the current directory. That is run in `bash` the 
command `ls -l | head -n 3`. 

```smalltalk
d _ Delay forMilliseconds: 50.
in _ nil.
out _ '/tmp/test.out' asFileEntry forceWriteStream .
err _  '/tmp/test.err' asFileEntry forceWriteStream .
proc _ UnixProcess forkJob: '/usr/bin/bash' 
                              arguments: {'-c'. 'ls -l | head -n 3'} 
	                      environment: nil 
 			      descriptors: {in. out. err.}.
[proc runState == #complete] whileFalse: [d wait].				
proc pid.
oExit _ proc 	exitStatus . 		
oOut _ out contents. 
oErr _ err contents. 			
{in. out. err} do: [ :f | f ifNotNil: [ f close ] ].
'exitCode: %d\noutput: %s' printf: {oExit. oOut withBlanksTrimmed } .  
"=> 'exitCode: 0
output: total 3808
drwxrwx---  3 p p    4096 Aug 18 12:54 AMQP
drwxrwx---  3 p p    4096 Aug 18 12:54 Cairo' "
```

### As before, but pass input through `stdin`
We are going to count the number of charaters of what is sent through `stdin` via `wc -c`. 
```smalltalk
d _ Delay forMilliseconds: 50.
'/tmp/test.in' asFileEntry fileContents: 'Hello World!'.
in _ '/tmp/test.in' asFileEntry readStream .
out _ '/tmp/test.out' asFileEntry forceWriteStream .
err _  '/tmp/test.err' asFileEntry forceWriteStream .
proc _ UnixProcess forkJob: '/usr/bin/bash' 
                              arguments: {'-c'. 'wc -c'} 
	                       environment: nil 
 				descriptors: {in. out. err.}.
[proc runState == #complete] whileFalse: [d wait].				
proc pid.
oExit _ proc 	exitStatus . 		
oOut _ out contents. 
oErr _ err contents. 			
{in. out. err} do: [ :f | f ifNotNil: [ f close ] ].
'exitCode: %d\noutput: %s' printf: {oExit. oOut withBlanksTrimmed } .  

"=> 'exitCode: 0
output: 12' "
```


## With `CommandShell`

**Problem**. I want to know how much free space I still have in my disks. This is half done 
if I know that in Linux I can get that info with `df -h`.

* **Solution-1**. This is the easiest solution. 
  * +] Requires only `OSProcess`, which is in the BaseSystem
  * +] Quite short to type in
  * +/-] It is **synchronous** with your code. This can be good and bad. When this commands end, the commands after it 
get executed. For the bad part read on. 
  * -] It your program to run takes a long time your Cuis is going to **lock** untill it has finished.
  * -] It is not obvious how to get an important piece of information which is the **exit code**.

```smalltalk
Feature require: 'OSProcess'. 

UnixProcess waitForCommandOutput: 'df -h'. 
" 'Filesystem                 Size  Used Avail Use% Mounted on
udev                       906M     0  906M   0% /dev
tmpfs                      186M  788K  186M   1% /run
/dev/mapper/vg01--vg-root   38G   16G   21G  43% /
tmpfs                      930M   24K  930M   1% /dev/shm
tmpfs                      5.0M     0  5.0M   0% /run/lock
/dev/sda2                  237M   99M  126M  45% /boot
/dev/sda1                  511M  8.3M  503M   2% /boot/efi
tmpfs                      186M   28K  186M   1% /run/user/111
tmpfs                      186M   24K  186M   1% /run/user/1000
' "
```


* **Solution-2**. More powerful.
  * -] Requires `CommandShell` which is an **external package** 
  * -] `CommandShell` is not fully working in Cuis
  * +] This way does **not lock** you system
  * +] You get the **exit code**.
  * +] Short to type
```smalltalk

Feature require: 'OSProcess'. 
Feature require: 'CommandShell'. 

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
NM 06-Sep-2021. Cuis version...


