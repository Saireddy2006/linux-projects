## Navigation and core commands
- pwd : show which folder I am in
- ls : list what is in the folder
- ls -l : list with permissions, owner, size, date
- cd folder : go into a folder
- cd .. : go up one folder
- cd ~ : go to my home folder (/home/saitej)
- mkdir name : create a folder
- touch file : create an empty file
- echo "text" > file : write text into a file (replaces content)
- echo "text" >> file : add text to the end of a file
- cat file : show what is in a file
- cp file folder/ : copy
- mv old new : rename
- mv file folder/ : move
- rm file : delete a file (no recycle bin!)
- rm -r folder : delete a folder and everything in it
- Paths start from where I am now (check the prompt)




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
- Command	What it does
- free -h			: memory usage
- df -h /			: disk space on the main disk
- du -sh folder		: how big a folder is
- ps aux			: snapshot of all processes
- ps aux | grep name	: find a specific process
- top			: live view of CPU and memory (q to quit)
- command &		: run something in the background
- kill PID		: stop a process politely
- kill -9 PID		: force-stop a stuck process
