## Users, groups and permissions
- useradd -m -s /bin/bash bob 	: create user with home folder and bash
- passwd bob 			: set password
- groupadd finance 		: create a group
- usermod -aG finance alice 	: add user to group (always use -a)
- id alice / getent group finance : check users and groups
- chown root:finance /srv/finance : set owner and group
- chmod 770 			: owner full, group full, others nothing
- r=4 w=2 x=1



##Processes and Resource Usage
Command	What it does
free -h			: memory usage
df -h /			: disk space on the main disk
du -sh folder		: how big a folder is
ps aux			: snapshot of all processes
ps aux | grep name	: find a specific process
top			: live view of CPU and memory (q to quit)
command &		: run something in the background
kill PID		: stop a process politely
kill -9 PID		: force-stop a stuck process
