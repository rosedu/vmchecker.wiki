# Welcome to the vmchecker wiki!

Join the [mailing list](mailto:vmchecker-dev@lists.rosedu.org) by visiting the [mailman page](http://lists.rosedu.org/cgi-bin/mailman/listinfo/vmchecker-dev).

## Requirements

vmchecker requires two machines: a storer and a tester

## Repository Structure

* `bin`: A directory that should be contained by the storer machine. It stores the following Python scripts :
    * `vmchecker-download-external-files`: A script to download files (that are not stored on the storer) required for testing from another system through SSH.
    * `vmchecker-init-course storer`: Initializes the directory path for a class storer machine. Its actions are:
        * Creates a sample config file named `config` in the current directory. It gets the sample config from `examples/config-template`.
	* Creates the repo for the assignments on the storer.
	* Create the implicit db if it does not exist.
	* Copy the example auth file from `examples/auth_file.json`.
	* Copy build and run example scripts into the root path
	* Run initialization tasks for the tester machine.
	* Run initialization tasks for the storer machine.
    * `vmchecker-init-course tester`: Initializes the directory path for a course tester machine.
    * `vmchecker-queue-manager`: Waits for assignments to appear and invoke `vmchecker-vm-executor` to handle them.
    * `vmchecker-submit`: Submit assignments from the command line.
    * `vmchecker-update-db`: Manually update the db storing info from the repo.
    * `vmchecker-view-grades`: Generates a HTML table containing student grades.
    * `vmchecker-vm-executor`: Starts a vm, reverts it to a known snapshot, tests a submission bundle (submission + tests), and closes the vm.

The `bin` folder must also reside on the tester machine, where `vmchecker-queue-manager` runs as a deamon. For each submission `vmchecker-vm-executor` is started.

Each class directory (`vmchecker-storer/`) contains a repository where assignments are saved. The repository follows a hierarchical structure consisting, on each level, of:
* 1st level: assignment name
* 2nd level: student name that submitted assignment for the 1st level
* 3rd level: submission id of submission by student for the given assignment
* 4th level: three items
     * `archive.zip`: a compressed archive of the submission
     * `archive/': a folder representing the uncompressed submission
     * `results/': a folder that stores assignment test results and grading