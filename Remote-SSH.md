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

In our case it shows `SSH: workstation` since `workstation` is the name of our remote host.

## Install extensions on the remote machine

Just like we did in the previous sections, we can install extensions on the remote machine.

- Go to `Extensions` in the activity bar

VS Code shows you all the extensions which are installed locally and on the remote machine.
It will also disable certain local extensions if they cannot be used on the remote machine.

To install an extension remotely, simply select a greyed out local extension and click `Install in SSH: workstation`:

<img width="1627" alt="remote_install_ext" src="https://github.com/user-attachments/assets/a7c28324-f356-4977-b924-d3a71dc7b230" />

## Settings on the remote machine

To modify VS Code user settings on the remote machine,

- Run `>Preferences: Open Remote Settings (JSON) (SSH: workstation)`

You can simply copy the contents of your local user settings to the remote file.

> **Note**: Be careful to adjust all paths in case they don't make sense for the remote machine. Settings for extensions which are not installed remotely will simply be greyed out and ignored.






