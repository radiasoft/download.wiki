## Installer Architecture

### Purpose of Installers

Installers are used to download and install Docker images. Running a simple server to serve the installers allows the following simple commands:

`curl https://radia.run | bash -s vagrant-sirepo-dev`

or if you are using [home-env](https://github.com/biviosoftware/home-env):

`radia_run vagrant-sirepo-dev`

to download and run the specified installer (in this case, `vagrant-sirepo-dev`). 
Both of these commands will run a version of [`index.sh`](https://github.com/radiasoft/download/blob/master/bin/index.sh) which will request the main program [`install.sh`](https://github.com/radiasoft/download/blob/master/bin/install.sh) from the install server. 

### What happens before an installer is run

[this should be explained later, try to get to the main points first]
If you have set the environment variable `$install_server` (see [Development Notes](FIXME)), the local version of `download/bin/install.sh` will be used.
Otherwise, github.com is the default install server (this is used as the install server in production).

[describe this less literally. what's the purpose of an installer? how do you write an installer?]
Once in `install.sh`, the code enters `install_main`. `install_main` goes through:

1. `install_init_vars`: Initializes variables for debugging and clean install.
2. `trap install_err_trap EXIT`: This ensures that `install_err_trap` will be run when the script receives the EXIT signal. `install_err_trap` logs the error and exits the script.
3. `install_msg "Log: $install_log_file"`: Outputs the path to the `$install_log_file`
4. `install_log install_main`: Logs the time entered install_main to `$install_log_file`
5. `install_args "$@"`: Handles arguments passed from the command line (alpha, debug, verbose, etc). Also
    sets `$install_repo`. Extra arguments for the installer are added to `$install_extra_args`.
6. `install_repo`: Gets correct url to download from, and calls `install_script_eval` which calls `install_download` to download the installer, then runs the installer script (`radiasoft-download.sh`) as well as the main function (In the example above, `vagrant_sirepo_dev_main`).
7. `install_clean`: Clean up temp dirs left over from installation.


### Parameters
Parameters that can be changed from the command line:
* alpha/beta/dev/prod: sets $install_channel to the channel passed
* debug: sets `$install_debug` and `$install_verbose` to 1
* quiet: sets `$install_debug` and `$install_verbose` to an empty string
* verbose: sets `$install_verbose` to 1

Additional arguments are added to `install_extra_args` and passed to the installer's main function.

### TODO Cascading Variables
how are variables cascaded inside subshells, docker etc.

### TODO How to call other installers
how to call other installers (note: discussion here between install_repo and install_repo_eval -- not sure myself what should be default)

`./bin/install.sh` contains functions that can be called within installers.

### TODO How to Debug