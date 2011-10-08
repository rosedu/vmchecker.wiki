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
1. Update penalty weights/timeout/etc.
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

1. [assignment cod-prima-tema]
  * Deadline = 2011.09.20 23:59:00
  * Machine = so-lin
  * Timeout=120
  * AssignmentTitle = Nume cu spatii (si paranteze, etc.) pentru prima tema
  * StatementLink = http://elf.cs.pub.ro/pc/wiki/teme/tema-1
  * OrderNumber = 1


1. [assignment cod-tema-2]
  * Deadline = 2011.10.20 23:59:00
  * Machine = so-win
  * Timeout=120
  * AssignmentTitle = A doua tema
  * StatementLink = http://elf.cs.pub.ro/so/wiki/teme/tema-1
  * OrderNumber = 2


1. [so-lin]
  * Tester=sanctuary
  * VMPath=/home/courses/so/vmware/2011/so-vm-linux-ubuntu/so-vm-linux-ubuntu.vmx
  * GuestUser=root
  * GuestPassword=student
  * GuestBasePath=/root/
  * GuestShellPath=/bin/bash
  * GuestHomeInBash=/root/
  * BuildScript=so-linux_vmchecker_build.sh
  * RunScript=so-linux_vmchecker_run.sh
  * KernelMessages=
  * HostCommand=
1. [so-win]
  * Tester=sanctuary
  * VMPath=/home/courses/so/vmware/2011/so-vm-win2k3/so-vm-win2k3.vmx
  * GuestUser=Administrator
  * GuestPassword=student
  * GuestBasePath=C:\cygwin\home\Administrator\
  * GuestShellPath=C:\cygwin\bin\bash.exe
  * GuestHomeInBash=/home/Administrator/
  * BuildScript=so-win_vmchecker_build.sh
  * RunScript=so-win_vmchecker_run.sh
  * KernelMessages=
  * HostCommand=

# Add new course to global list
    $ ssh root@elf.cs.pub.ro
    elf:~# emacs /etc/vmchecker/config.list
    Add this to the file:
    PC:/home/pc/vmchecker-storer/config
