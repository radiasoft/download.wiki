## Installer Architecture

The purpose of an installer is to allow users to run a script dynamically on any computer that has curl and bash. 
Usually this is to add new packages or configuration to an existing computer or virtual machine.

Running a simple server to serve the installers allows the following simple commands:

`curl https://radia.run | bash -s vagrant-sirepo-dev`

or if you are using [home-env](https://github.com/biviosoftware/home-env):

`radia_run vagrant-sirepo-dev`

to download and run the specified installer (in this case, `vagrant-sirepo-dev`). 
Both of these commands will run a version of [`index.sh`](https://github.com/radiasoft/download/blob/master/bin/index.sh) 
which will request the main program [`install.sh`](https://github.com/radiasoft/download/blob/master/bin/install.sh) 
from the install server. 

### Writing an Installer

There are decisions to be made when writing an installer. 

The installer can be included in [radiasoft/download/installers](https://github.com/radiasoft/download/tree/master/installers), 
or it can be located in its own repo. 
There are pros and cons to using a modular vs mono repo approach. 
For example, in the case of the [python-ci](https://github.com/radiasoft/download/blob/master/installers/python-ci/radiasoft-download.sh) 
installer, it is included in the download repo because it is used across multiple repos and is okay to be accessed by any user. 
Other repos, such as [radiasoft/jupyter.radiasoft.org](https://github.com/radiasoft/jupyter.radiasoft.org), 
can be found separately. 
This way it can be used by users who need it without needing to be added to the download repo. 
Modularized repos also allow users to create their own installers without modifying [radiasoft/download](https://github.com/radiasoft/download).

You will need to determine what resources (parameters, files, packages, etc.) the installer will need and how it will access them. 
Files that need to be passed from the installer can be provided as heredocs, 
such as the scripts in [sirepo-ci-build](https://github.com/radiasoft/download/blob/master/installers/sirepo-ci-build/radiasoft-download.sh). 
Installers can download and install other installers with `install_repo_eval`. 
For example, [ci-pull-request](https://github.com/radiasoft/download/blob/master/installers/ci-pull-request/radiasoft-download.sh) 
uses `install_repo_eval` to call [python-ci](https://github.com/radiasoft/download/blob/master/installers/python-ci/radiasoft-download.sh).

Parameters can be cascaded from the installer. 
For example, `build_docker_post_hook` is passed from 
[sirepo-ci-build](https://github.com/radiasoft/download/blob/master/installers/sirepo-ci-build/radiasoft-download.sh) 
when calling `install_repo container-build` and ends up being used in [`radiasoft/containers` `build_image()`](https://github.com/radiasoft/containers/blob/master/bin/build-docker.sh#L29).

### installers/rpm-codes
`installers/rpm-code/codes` contains installers for rpms for external codes and other utilities used in Sirepo and other Radiasoft repos. These installers may install necessary dependencies, then download, build, and install the rpm for the code.

See [installers/rpm-code/README.md](https://github.com/radiasoft/download/blob/master/installers/rpm-code/README.md) for instructions on how to start the dev server for these installers, build rpm-code container, and build packages.

### Parameters

Parameters 
Parameters can be passed on the command line before the installer name, or they can be set as environment variables. 
Using environment variables can be more convenient if you tend to use the same settings 
(for example, if you are developing and always want to enable `$install_debug` and `$install_verbose`).

#### Install Channel
Passing `alpha`/`beta`/`dev`/`prod` sets `$install_channel` to the channel passed. `$install_channel` is used to pull the correct version of an image from Docker. If not passed, `$install_channel` defaults to `prod`.

#### Debug
Passing `debug` enables `$install_debug` to provide debug output during the install, which includes a complete trace of all shell commands (i.e. set -x is called). 

#### Quiet/Verbose
Passing `quiet`/`verbose` toggles `$install_verbose` which, if enabled, provides additional logging output during the install. 
`quiet` also disables debug output.

#### Additional Arguments
Additional arguments are added to `$install_extra_args`, which are passed to the installer's main function.

### What happens before an installer is run

If you have set the environment variable `$install_server` (see [Development Notes](https://github.com/radiasoft/download#development-notes)), a specific server will be used, e.g. the local version of `download/bin/install.sh` can be used.
Otherwise, github.com is the default install server (this is used as the install server in production).

Once in `install.sh`, the code enters `install_main`. `install_main` goes through:

1. `install_init_vars`: Initializes variables for debugging and clean install.
2. `trap install_err_trap EXIT`: This ensures that `install_err_trap` will be run when the script receives the EXIT signal. `install_err_trap` logs the error (if any) and exits the script.
3. `install_msg "Log: $install_log_file"`: Outputs the path to the `$install_log_file`
4. `install_log install_main`: Logs the time entered install_main to `$install_log_file`
5. `install_args "$@"`: Handles arguments passed from the command line (alpha, debug, verbose, etc). Also
    sets `$install_repo`. Extra arguments for the installer are added to `$install_extra_args`.
6. `install_repo_internal`: Gets correct url to download from, and calls `install_script_eval` which calls `install_download` to download the installer, then runs the installer script (`radiasoft-download.sh`) as well as the main function (In the example above, `vagrant_sirepo_dev_main`).
7. `install_clean`: Clean up temp dirs left over from installation.