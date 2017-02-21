* Memory address
* cpu cycles (also known as cpu time
* cpu priority ER NI nice value -> to assign a different cpu priority

******Example to lower priority
Renice is a Linux command to lower its priority and demands of a process on system resources
**renice  16 [-p PID]**
    Where PID is the process id

grep is a sorting command

student@mysql-debian:~$ ps aux | grep term
student   2361  0.0  0.3 411436 26992 ?        Sl   13:14   0:00 /usr/lib/gnome-terminal/gnome-terminal-server
     |     |                                                       |
     |     |                                                       |
     |     |                                                       |----Full path of command that started the process
     |     |
     |     |-----This is the process ID (PID)
     |------This is the user id of the owner of the process (UID)

---

* Processes are started by other processes
* For a visualization of process intheritance/which processes started which processes, use **pstree**
* Process permissions to the filesystem are locked down by the user and group permissions, meaning a process only has permissions to the area of the filesystem that the user they're running as has permissions to.
