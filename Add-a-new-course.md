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

# Create ssh key to connect to tester machine (e.g. sanctuary.cs.pub.ro)
    pc@elf:~/vmchecker-storer$ ssh-keygen -f ~/.ssh/id_rsa-vmchecker -N '' # creates a key with no password


# Edit vmchecker config file
    pc@elf:~/vmchecker-storer$ emacs config
1. CourseName = Programarea calculatoarelor
1. Update holiday start/finish and upload active/inactive date ranges
1. [storer]
  * Hostname = elf.cs.pub.ro
  * Username = pc
  * SSHId = /home/pc/.ssh/id_rsa-vmchecker
  * KnownHostsFile = /home/pc/.ssh/known_hosts
1. [tester sanctuary]
  * VmType = VmwareNodatastore
  * Hostname = sanctuary.cs.pub.ro
  * Username = so
  * QueuePath = vmchecker/2011/queue

