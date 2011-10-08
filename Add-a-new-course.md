# Create PC user

    $ ssh root@elf.cs.pub.ro
    elf:~# adduser pc # don't set a password; use ssh keys
    elf:~# su - pc
    pc@elf:~$ ssh pc@localhost # creates .ssh directory with default permissions
    pc@elf:~$ emacs .ssh/authorized_keys # put your id_rsa.pub key here and log-out

# Init vmchecker
    $ ssh pc@elf.cs.pub.ro
    pc@elf:~$ mkdir vmchecker-storer
    pc@elf:~$ cd vmchecker-storer/
    pc@elf:~/vmchecker-storer$ vmchecker-init-course storer 

# Edit vmchecker config file
    pc@elf:~/vmchecker-storer$ emacs config

