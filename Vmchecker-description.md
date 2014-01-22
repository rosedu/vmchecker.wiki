# Description

Vmchecker is a grading platform built by the students of Politehnica University of Bucharest.
Vmchecker has two virtual machines:
- a tester virtual machine, where the homeworks are graded.
- a storer virtual machine where the homeworks are uploaded and stored.

# Authentication process

The vmchecker GUI authentication is made through the university LDAP server. If the user isn't on the LDAP server, then the user is searched in a plain text file, where the user names and the passwords are saved.

# Uploading a file
In order to upload a homework a user must log in the current GUI, browse for the homework archive and click submit. 
On the click of the submit button a new directory is created in the course name with the user name and the homework archive, if it does not exist. 

Directory tree example:

![Directory tree](http://swarm.cs.pub.ro/~cdidii/upload/screenshot26.png)
* "current" - a symbolic link to the last homework upload
* sb_2012.11.03_15.22.47_rnd189 - homework submission example(current may point to it if it is the last submission)
* archive.zip - the uploaded homework
* archive - it is archive.zip unzipped

The results directory is created after the homework is sent to the tester machine and graded.
* submission-config - contains assignment details
* grade.vmr - contains the grades given by the teacher
* run-stdout.vmr - contains the results of the autoamtic tests.
* build-stdout.vmr - contains the results of the build

# Adding a new course 

> <div>├── vmchecker</div>
> <div>│   ├── acl.config</div>
> <div>│   ├── config.list</div>
> <div>│   └── ldap.config</div>

In order to add a new course, a user must add the course in the config.list file

<div>Example:</div> 
<div>SO:/home/so/vmchecker-storer/config</div>
<div>USO:/home/uso/vmchecker-storer/config</div>

The user must also complete the config file for the course. See a config file example at [0].

# Adding a new assignment

In order to add a new assignment the user must:
* add the assignment in the config file.
* upload the assignment's tests.
* upload the run script.
* upload the build script

> <div>/home/course_name/vmchecker-storer
> <div> &nbsp; &nbsp; &nbsp;             |--tests
> <div>  &nbsp; &nbsp; &nbsp;             | &nbsp; &nbsp; &nbsp;   |--homework1_tests.zip</div>
> <div>  &nbsp; &nbsp; &nbsp;             |--build.sh</div>
> <div>  &nbsp; &nbsp; &nbsp;             |--run.sh</div>
> <div>    &nbsp; &nbsp; &nbsp;           |--config</div>
> <div>    &nbsp; &nbsp; &nbsp;           |--auth_file.json</div>
> <div>     &nbsp; &nbsp; &nbsp;          |--vmchecker.db</div>
<br>            
<div>"auth_file.json" - a plain text file that contains the user name and password for the users that are not in the ldap server.</div>
<div>vmchecker.db - a SQLite3 database that contains the paths to the homework's archives which will be graded</div>

[0] [Course config file](https://github.com/vmchecker/vmchecker/blob/master/vmchecker/examples/config-template)