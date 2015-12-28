# Adding a New Course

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
```

## Creating a new storer at the start of a new school year

```
mkdir vmchecker-storer-2099 # create a new folder
cd vmchecker-storer-2099 # go into the folder
vmchecker-init-course storer # this will init the folder with default config files and DB
# copy/modify config, scripts, tests from previous years
cd ..
rm vmchecker-storer # in our usecase, vmchecker-storer is a symlink to vmchecker-storer-98
ln -s vmchecker-storer-2099 vmchecker-storer # create a symlink to the new folder
```

**Warning**: simply copying the old storer folder will lead to loss of permissions, and among others it will make it impossible to save the results for each submission.