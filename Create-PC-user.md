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

# Add ssh-key to so@sanctuary.cs.pub.ro (or your designated tester machine)
    $ ssh so@sanctuary.cs.pub.ro
    so@sanctuary:~$ emacs .ssh/authorized_keys

# Test connection and also save the fingerprint to .ssh/known_hosts
    pc@elf:~$ ssh -i .ssh/id_rsa-vmchecker so@sanctuary.cs.pub.ro
    The authenticity of host 'sanctuary.cs.pub.ro (141.85.227.120)' can't be established.
    RSA key fingerprint is 8a:0a:51:86:46:85:17:85:b6:84:3d:e1:b5:68:45:01.
    Are you sure you want to continue connecting (yes/no)? yes

# Add so@sanctuary.cs.pub.ro's public key in pc@elf.cs.pub.ro's authorized_keys
    pc@elf:~$ emacs .ssh/authorized_keys
    # paste-in so@sanctuary.cs.pub.ro's password

# Make private key readable by www-data (grants www-data read access to the file)
    pc@elf:~/.ssh$ setfacl -m u:www-data:r id_rsa-vmchecker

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

# Add tests to vmchecker-storer/tests/cod-prima-tema.zip and vmchecker-storer/tests/cod-tema-2.zip


# Add new course to global list
    $ ssh root@elf.cs.pub.ro
    elf:~# emacs /etc/vmchecker/config.list
    Add this to the file:
    PC:/home/pc/vmchecker-storer/config
