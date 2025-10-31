In the following, we describe two different ways how we can debug our code directly in VS Code:

- Using the **CodeLLDB** extension together with the _lldb_ debugger
- Using **Microsoft's C/C++ extension**

The author suggests to use the latter because of its simplicity.

# Compile with debug flags

Before using a debugger, it is probably a good idea to compile our code in debug mode. If you haven't done so,

- Run `>CMake: Select a Variant` and select `Debug`
- Run `>Cmake: Build`

This creates a (new) build directory (`build.Clang-21.1.2-Debug` in our case).

# CodeLLDB

In contrast to Microsoft's C/C++ extension, **clangd** does not come with a debugging feature.

Here we show how to use the **CodeLLDB** extension together with the _lldb_ debugger.

## Install the extension

To install/enable the extension, follow the same steps as in the previous sections.

<img alt="codelldb_extension" src="https://github.com/user-attachments/assets/8d80d99f-0a27-4737-93d4-7d879340f6be" />

## Create a template `launch.json`

To use the debugger in VS Code, we have to provide a `launch.json` file.
Fortunately, **CodeLLDB** makes it fairly easy to generate a basic template:

- Click on `Run and Debug` in the activity bar (triangle with the bug)
- Choose `create a launch.json file`
- Select `CodeLLDB`

This creates a `launch.json` in our project settings folder `.vscode`:

<img alt="codelldb_launch_json0" src="https://github.com/user-attachments/assets/efa5c8ca-80a0-49b4-bac5-aeb5b10ae289" />

Apply the following changes:

<img width="704" height="362" alt="codelldb_launch_json1" src="https://github.com/user-attachments/assets/f93d31d4-58c0-41f6-a3d5-1927bceaa026" />

## Set a breakpoint

To set a breakpoint,

- Open the source file `./examples/ex2.cpp`
- Click next to the line number 9

<img alt="codelldb_breakpoint" src="https://github.com/user-attachments/assets/fbc0e224-00d3-4175-a7d1-44590a4b8f1d" />

The red dot indicates that a breakpoint has been set on this specific line.

## Start the debugger

- Click on `Run and Debug` in the activity bar
- Click the green play icon next to `Debug ex2`
- Start debugging

We can now examine variables, step into functions, etc.

It is also possible to use the usual commands in the _Debug Console_:

<img alt="codelldb_debug" src="https://github.com/user-attachments/assets/cc8f3e5e-9126-400d-bf47-45c07f757fb3" />

## Add another configuration

If we want to debug a different executable or run the same executable with different input arguments, we can simply add a new configuration to the `launch.json` file:

<img width="704" height="505" alt="codelldb_launch_json2" src="https://github.com/user-attachments/assets/e54a0d08-a00f-4899-8a3a-00960f87cf9d" />

And select the configuration from the drop down menu next to the green play icon in the `Run and Debug` window:

<img width="317" alt="codelldb_debug_ex3" src="https://github.com/user-attachments/assets/cb4a0fb4-909c-4f80-ba87-edf46bd2e11b" />

