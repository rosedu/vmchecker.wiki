It is currently recommended that each course gets its own user on the storer machine.

```
adduser new_course --disabled-password

cd /home/new_course
mkdir vmchecker-storer && cd vmchecker-storer
vmchecker-init-course storer

# TODO: edit config file according to the instructions inside

# if the assignment is called 1-assignment-help
# a test archive called 1-assignment-help.zip 
# should be located in ~/vmchecker-storer/tests

# activate the new course
echo "NEWCOURSE:/home/new_course/vmchecker-storer/config" >> /etc/vmchecker/config.list

