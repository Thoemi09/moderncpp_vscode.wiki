In contrast to Microsoft's C/C++ extension, **clangd** does not come with a debugging feature.
Instead, we will use the **CodeLLDB** extension together with the _lldb_ debugger.

# Install the extension

To install/enable the extension, follow the same steps as in the previous sections.

<img width="955" alt="codelldb_ext" src="https://github.com/user-attachments/assets/53ee07dd-e434-4f95-9890-de6e5aef4eec" />

# Get started

## Create a template `launch.json`

To use the debugger in VS Code, we have to provide a `launch.json` file.
Fortunately, **CodeLLDB** makes it fairly easy to generate a basic template:

- Click on `Run and Debug` in the activity bar
- Choose `create a launch.json file`
- Select `LLDB`

This creates a `launch.json` in our project settings folder `.vscode`:

<img width="1623" alt="codelldb_launch_json" src="https://github.com/user-attachments/assets/0bd6ac10-190a-474f-bb81-f2fe06d5c9c9" />

## Compile with debug flags

Before using the debugger, it is probably a good idea to compile our code in debug mode. If you haven't done so,

- Run `>CMake: Select a Variant` and select `Debug`
- Run `>Cmake: Build`

This creates a new build directory (`build.Clang-19.1.2-Debug` in our case).

## Update `launch.json` to debug the executable `ex2`

Now open again the `launch.json` file and apply the following changes:

<img width="1623" alt="codelldb_debug_ex2" src="https://github.com/user-attachments/assets/d974266f-fda7-482a-a57d-7c25f40af3ce" />

## Run the debugger

### Set a breakpoint

To set a breakpoint,

- Open the source file `./examples/ex2.cpp`
- Click next to the line number 9

<img width="1623" alt="codelldb_breakpoint" src="https://github.com/user-attachments/assets/9a598c8b-2f01-4781-8bcb-6989794a3a17" />

The red dot indicates that a breakpoint has been set on this specific line.

### Start the debugger

- Click on `Run and Debug` in the activity bar
- Click the green play icon next to `Debug ex2`
- Start debugging

We can now examine variables, step into functions, etc.

It is also possible to use the usual commands in the _Debug Console_:

<img width="1623" alt="codelldb_debugging" src="https://github.com/user-attachments/assets/a3429786-d2d0-4ce1-9dc3-ff35b46657bd" />

## Add another configuration

If we want to debug a different executable or run the same executable with different input arguments, we can simply add a new configuration to the `launch.json` file and select the configuration from the drop down menu next to the green play icon in the `Run and Debug` window:

<img width="1623" alt="codelldb_add_config" src="https://github.com/user-attachments/assets/fc94404f-d5f2-462d-8248-e1c3c6b3d55a" />
<img width="317" alt="codelldb_debug_ex3" src="https://github.com/user-attachments/assets/cb4a0fb4-909c-4f80-ba87-edf46bd2e11b" />

