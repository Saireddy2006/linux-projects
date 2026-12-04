## Users, groups and permissions
- useradd -m -s /bin/bash bob : create user with home folder and bash
- passwd bob : set password
- groupadd finance : create a group
- usermod -aG finance alice : add user to group (always use -a)
- id alice / getent group finance : check users and groups
- chown root:finance /srv/finance : set owner and group
- chmod 770 : owner full, group full, others nothing
- r=4 w=2 x=1
