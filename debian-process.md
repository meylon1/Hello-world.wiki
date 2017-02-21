
* memory/ address 
* cpu cycle (also known as cpu time)
* cpu priority ER NI nice value -> to assign a different value 

***
example to lower the priority of a process:
```renice 16 -p``` <PID> can put -p in the square brackets"
 >where  PID is the process of id
 * example: ```renice 20 -1919 ```
* identity: PID (process id) and user example: student@mysql-debian:~$ ___ps aux | grep term___
* student 1950 0.0 2.5 411436 26972 ? Sl 13:15 0:00 /usr/lib/gnome-terminal/gnome-terminal-server student 2435 0.0 0.2 12728 2260 pts/0 S+ 13:22 0:00 grep term student@mysql-debian:~$ ``` grep comd``` is assorting command which is assorting for grep terminal
| (pipe command to draw line down ) | | | | | | | | |-------- ful;l path of the command that start | |------this is the process ID (PID) |----------------this is user id of the owner of the process (UID) pstree gives output of every process begining with the first process and which process initialized others

=== processes are started by other process===
* for a virtualization of process inheritance/which processes started which process use "pstree"
* process permission to the file system are locked down by the user and group permissions, meaning a process only has permissions to the area of the file system that the user they're running as has perms to.



