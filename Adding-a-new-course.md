It is currently recommended that each course gets its own user on the storer machine.

```
adduser new_course --disabled-password

cd /home/new_course
mkdir vmchecker-storer
vmchecker-init-course storer



# activate the new course
echo "NEWCOURSE:/home/new_course/vmchecker-storer/config" >> /etc/vmchecker/config.list

