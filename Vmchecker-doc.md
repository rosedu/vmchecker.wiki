Vmchecker requires two machines 
				- a storer
				- a tester

Main directories description:

*  bin - a directory that should be contained by the storer machine . It has the following python scripts :
		
       *  vmchecker-download-external-files A script to download files (that are not stored on vmchecker-storer)that required for testing from another system through ssh.

       *  vmchecker-init-course storer - Initialises the directory path for a course storer machine and it does the following:
	* creates an example config file to a file named 'config' in the current directory. It get the example config from examples/config-template
	* Creates the repo for the assignments on the storer.
	* Create the implicit db if it does not exist.
	* Copy the example auth file from examples/auth_file.json.
	* Copy build and run example scripts into the root path
	* Run initialization tasks for the tester machine.
	* Run initialization tasks for the storer machine.

       * vmchecker-init-course tester - Initialises the directory path for a course tester machine
       * vmchecker-queue-manager - wait for assignments to appear and invoke vmchecker-vm-executor to handle them.
       * vmchecker-submit - A tool used to submit homework from the command line.
       * vmchecker-update-db - Script to manually update the db storring info from the repo
       * vmchecker-view-grades - Generates a HTML table containing the students' grades.
       * vmchecker-vm-executor - A script that starts a vm, reverts it to a known snapshot, tests a submission bundle (submission + tests), and closes the vm


* Vmchecker/bin in on the tester machine , where vmchecker-queue-manager runs as a deamon and for each submission vmchecker-vm-executor is started.

* Each course directory has the following files:
 * repo where all the assignments are saved
 * name of an assignment
 * name of the student that submitted the files for testing
 * a submission id
 * archive.zip the submitted archive
 * archive  the unzipped files
 * results contains various files of the students output and grade.
