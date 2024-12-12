The **Remote-SSH** extension lets us use a remote machine as our development environment while running VS Code locally.
The source code is located on the remote machine.

# Preliminary setup

We are assuming the following tasks have been done beforehand:

- The remote host that we want to connect to is defined in the local SSH configuration file `~/.ssh/config`.
- The toy repository has been cloned and set up on the remote machine as described in [Basic VS Code setup](https://github.com/Thoemi09/moderncpp_vscode/wiki/Basic-VS-Code-setup).

# Install the extension

To install/enable the extension, follow the same steps as in the previous sections.

<img width="962" alt="remote_ext" src="https://github.com/user-attachments/assets/e0f2840e-9ad0-4810-aa7f-0c620540cce6" />

# Get started

## Connect to Host

To establish a connection to the remote machine,

- Run `>Remote-SSH: Connect to Host...`
- Select your host from the pop up window (`workstation` in our case)

<img width="1623" alt="remote_connect" src="https://github.com/user-attachments/assets/9eec6a98-c49f-4754-8513-13b965d2dc25" />

This opens a new VS Code window that is connected to the remote host (see bottom left corner):

<img width="1515" alt="remote_new_window" src="https://github.com/user-attachments/assets/8d048cc0-a0ee-464a-83bb-6b843941e364" />

## Install extensions on the remote machine

Just like we did in the previous sections, we can install extensions on the remote machine.

- Go to `Extensions` in the activity bar

VS Code shows you all the extensions which are installed on the local and on the remote machine.
It will also disable certain local extensions if they cannot be used on the remote machine.

To install an extension remotely, simply select a greyed out local extension and click `Install in SSH: workstation`:

<img width="1627" alt="remote_install_ext" src="https://github.com/user-attachments/assets/a7c28324-f356-4977-b924-d3a71dc7b230" />

## Settings on the remote machine

To modify VS Code user settings on the remote machine,

- Run `>Preferences: Open Remote Settings (JSON) (SSH: workstation)`

You can simply copy the contents of your local user settings to the remote file.

> **Note**: Be careful to adjust all paths in case they don't make sense for the remote machine. Settings for extensions which are not installed remotely will simply be greyed out and ignored.

## Open the workspace on the remote machine

To open a folder on the remote machine,

- Run `>File: Open Folder...`
- Select the remote workspace folder `moderncpp_vscode`

<img width="1624" alt="remote_open_folder" src="https://github.com/user-attachments/assets/7c998b50-6eed-4ea7-aebf-0dc6b61d16d4" />

## Configure CMake

First, follow the same steps as in [Setting the source directory](https://github.com/Thoemi09/moderncpp_vscode/wiki/CMake-Tools#setting-the-source-directory).

Setting up the CMake kits can be a little bit more complicated.

Often we want to connect to an HPC cluster which uses _Environment modules_.
In this case, we don't want **CMake Tools** to find the kits for us.
Instead, we will add them manually by running `>CMake: Edit User-Local CMake Kits`:

<img width="1624" alt="remote_cmake_kits" src="https://github.com/user-attachments/assets/388045d3-d5fa-4124-852f-3f539f8c71c0" />

The first kit we added is
```JSON
{
  "name": "GCC 12",
  "compilers": {
    "C": "gcc",
    "CXX": "g++",
    "Fortran": "gfortran"
  },
  "isTrusted": true,
  "environmentSetupScript": "/mnt/home/thahn/scripts/compilers/init_gcc12.sh",
  "description": "v12.2.0"
}
```

As you can see, we did not specify any absolute paths for the compilers.
Instead, we will bring them into the `PATH` by loading the right modules with the setup script `/mnt/home/thahn/scripts/compilers/init_gcc12.sh`.
The script is located on the remote machine and contains the following lines:

```bash
module purge
module load modules/2.2
module load gcc/12
module load cmake
module load git
module load python
```

Of course, you will need to adjust this file for the remote machine that you are connected to.

## Build and Run

Once we have all our kits defined, we can [Select a kit + variant and configure the project](https://github.com/Thoemi09/moderncpp_vscode/wiki/CMake-Tools/_edit#select-a-kit--variant-and-configure-the-project) and [Build the project](https://github.com/Thoemi09/moderncpp_vscode/wiki/CMake-Tools#build-the-project).

To [Run tests and examples](https://github.com/Thoemi09/moderncpp_vscode/wiki/CMake-Tools#run-tests-and-examples) from the terminal, we might have to load the corresponding modules first.

<img width="1624" alt="remote_run" src="https://github.com/user-attachments/assets/143675a4-3732-48d8-931f-c50ff7c5b233" />

Otherwise, you can simply run them directly from the Status Bar.

## clangd

We can also check that the language server works as expected by opening the `./src/linalg.cpp` file and hovering over `nda::matrix`:

<img width="1624" alt="remote_hover" src="https://github.com/user-attachments/assets/09533be7-042a-4a4c-bcfe-b2d0d496d121" />

## CodeLLDB and Debugging

If you don't need any specific environment setup for your executable, you can simply follow the steps in the [CodeLLDB](https://github.com/Thoemi09/moderncpp_vscode/wiki/CodeLLDB) section.

If your executable depends on certain environment modules to be loaded beforehand, it might be easier to debug from the command line or use [Dev Containers](https://github.com/Thoemi09/moderncpp_vscode/wiki/Dev-Containers) as explained in the next section.
