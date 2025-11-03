The **Remote-SSH** extension lets us use a remote machine as our development environment while running VS Code locally.
The source code is located on the remote machine.

# Preliminary setup

We are assuming the following tasks have been done beforehand:

- The remote host that we want to connect to is defined in the local SSH configuration file `~/.ssh/config`.
- The toy repository has been cloned and set up on the remote machine as described in [Overview of the toy repository](https://github.com/Thoemi09/moderncpp_vscode/wiki/Overview-of-the-toy-repository).

# Install the extension

To install/enable the extension, follow the same steps as in the previous sections.

<img alt="remote_extension" src="https://github.com/user-attachments/assets/53ec4487-77fe-443b-8900-bfede44c6a4d" />

# Get started

## Connect to Host

To establish a connection to the remote machine,

- Run `>Remote-SSH: Connect to Host...`
- Select your host from the pop up window (`workstation` in our case)

<img alt="remote_connect" src="https://github.com/user-attachments/assets/9f898657-30b8-494b-9417-f654d76c0f9f" />

This opens a new VS Code window that is connected to the remote host (see bottom left corner):

<img alt="remote_connection_established" src="https://github.com/user-attachments/assets/b4746069-cb9b-404a-ba5d-16a2540a8ddf" />

## Install extensions on the remote machine

Just like we did in the previous sections, we can install extensions on the remote machine.

- Go to `Extensions` in the activity bar

VS Code shows you all the extensions which are installed on the local and on the remote machine.
It will also disable certain local extensions if they cannot be used on the remote machine.

To install an extension remotely, simply select a greyed out local extension and click `Install in SSH: workstation`:

<img alt="remote_install" src="https://github.com/user-attachments/assets/195e3aef-0b1c-4f2a-bb33-4061cc109084" />

For this tutorial, we are going to install the following extensions on the remote machine:

<img width="302" height="328" alt="remote_after_install" src="https://github.com/user-attachments/assets/2b740f1d-5541-434e-a718-3439c1c6c601" />

## Settings on the remote machine

To modify VS Code user settings on the remote machine,

- Run `>Preferences: Open Remote Settings (JSON) (SSH: workstation)`

You can simply copy the contents of your local user settings to the remote file.

> **Note**: Be careful to adjust all paths in case they don't make sense for the remote machine. Settings for extensions which are not installed remotely will simply be greyed out and ignored.

In our case, we simply 

- copied the local settings,
- simplified `cmake.buildDirectory` and `cmake.installPrefix` (VS Code doesn't recognize `${buildKitVendor}` and `${buildKitVersion}` on our remote machine), 
- added a `cmake.cmakePath` setting and 
- changed the path of the _clangd_ executable:

<img width="794" height="267" alt="remote_settings" src="https://github.com/user-attachments/assets/23fe9eb2-6d02-402a-bb8c-f7124698bf68" />

## Open the workspace on the remote machine

To open a folder on the remote machine,

- Run `>File: Open Folder...`
- Select the remote workspace folder `moderncpp_vscode`

<img width="1624" alt="remote_open_folder" src="https://github.com/user-attachments/assets/7c998b50-6eed-4ea7-aebf-0dc6b61d16d4" />

## Configure CMake

First, follow the same steps as in [Setting the source directory](https://github.com/Thoemi09/moderncpp_vscode/wiki/CMake-Tools#setting-the-source-directory) and in [Scan and edit kits](https://github.com/Thoemi09/moderncpp_vscode/wiki/CMake-Tools#scan-and-edit-kits).

Setting up the CMake kits can be a little bit more complicated.

Often we want to connect to an HPC cluster which uses _Environment modules_.
In this case, we don't want **CMake Tools** to find the kits for us.
Instead, we will add them manually by running `>CMake: Edit User-Local CMake Kits`:

<img alt="remote_kits" src="https://github.com/user-attachments/assets/746c24d6-f6b7-46fa-9a2b-896641f7273c" />

We will use and focus on the following kit:

```JSON
{
  "name": "Clang-19.1.7",
  "compilers": {
    "C": "clang",
    "CXX": "clang++",
    "Fortran": "gfortran"
  },
  "isTrusted": true,
  "environmentSetupScript": "/mnt/home/thahn/scripts/mymodules2.4/clang-py3-mkl.sh",
  "description": "Development environment using llvm19 and intel-mkl",
  "keep": true,
  "cmakeSettings": {
    "CMAKE_CXX_FLAGS": "${env:CXXFLAGS} -I/mnt/sw/nix/store/hfz0assy0i6nxj3l7f3vfl6md1794lfs-cuda-12.5.1/include -I/mnt/sw/nix/store/xr2bwj18vpfgljj56vrbskavicnd8ixv-llvm-19.1.7/include -I/mnt/sw/nix/store/bxyc4126c41qsmgznz224p1krgvxzcj6-hwloc-2.11.1/include -I/mnt/sw/nix/store/5k6q3mp0zy5jypinnhla9h364ifmfrhw-boost-1.87.0/include -I/mnt/sw/nix/store/fx4s301kfywhjkdqaldc721gdabrlwkz-hdf5-1.12.3/include -I/mnt/sw/nix/store/l3vka19z7hajn2qxhsd6ja0k07vcg99z-nfft-3.5.3/include -I/mnt/sw/nix/store/zlzq2k4r6gvpfrlzhaif4pfp63fsar8s-fftw-3.3.10/include -I/mnt/sw/nix/store/zdyfpzfxp0r5k16s10xb66l7qih5ldan-gmp-6.3.0/include -I/mnt/sw/nix/store/b11qsc8pddw779l2cqsvvpjf9rkgcrrv-python-3.12.9-view/include -I/mnt/sw/nix/store/pa59vldasm7gxpr7dkijhk09q5qq63q1-openmpi-4.1.8/include -I/mnt/sw/nix/store/5cfsn3h63k3mp3sjqars1hzdpa0bb6k6-magma-2.9.0/include -I/mnt/sw/nix/store/mmj2ni52w5xf531q81msvz2n3qk2sva1-flexiblas-3.4.2/include -I/mnt/sw/nix/store/mjpb8cncb34xrb245zl0bzzrnd54z3i9-gdb-15.2/include -I/mnt/sw/nix/store/xpar4v99p64z5f5s6gjbbvsvg0lfbgi4-gcc-14.2.0/include"
  }
}
```

As you can see, we did not specify any absolute paths for the compilers.
Instead, we will bring them into the `PATH` by loading the right modules with the setup script `/mnt/home/thahn/scripts/mymodules2.4/clang-py3-mkl.sh`.
The script is located on the remote machine and contains:

```bash
$ cat scripts/mymodules2.4/clang-py3-mkl.sh
module load mymodules2.4/clang-py3-mkl
```

Here, we simply load the module the sets up the environment on our remote machine, i.e. loads other modules and sets environment variables.
What exactly needs to be done in the environment setup script depends a lot on your remote machine and the requirements of your project.

> **Note**: We are also including directories of various loaded libraries with the `CMAKE_CXX_FLAGS` CMake variable. This is needed in our case for a better coding experience, otherwise VS Code cannot find the necessary header files.

## Build and Run

Once we have all our kits defined, we can [Select a kit + variant and configure the project](https://github.com/Thoemi09/moderncpp_vscode/wiki/CMake-Tools#select-a-kit--variant-and-configure-the-project) and [Build the project](https://github.com/Thoemi09/moderncpp_vscode/wiki/CMake-Tools#build-the-project).

<img alt="remote_configure_and_build" src="https://github.com/user-attachments/assets/6223d1df-e62f-408d-a5c2-139449fc842c" />

To [Run tests and examples](https://github.com/Thoemi09/moderncpp_vscode/wiki/CMake-Tools#run-tests-and-examples) from the terminal, we might have to load the corresponding modules first.

<img alt="remote_run_tests" src="https://github.com/user-attachments/assets/29bd6a2d-a9a3-4fd1-b581-788f0ca9caeb" />

Otherwise, you can simply run them directly in VS Code with `>CMake: Run Tests`.

## clangd

We can also check that the language server works as expected by opening the `./src/linalg.cpp` file and hovering over `nda::matrix`:

<img alt="remote_clangd" src="https://github.com/user-attachments/assets/484f7b86-52d2-422b-baac-92ea74074031" />

## Debugging

Debugging on a remote machine via VS Code does not work out of the box in our case.

You can try the approaches described in the [Debugging](https://github.com/Thoemi09/moderncpp_vscode/wiki/Debugging) section.

If they don't work, we recommend to debug via the command line or to use [Dev Containers](https://github.com/Thoemi09/moderncpp_vscode/wiki/Dev-Containers) as explained in the next section.
