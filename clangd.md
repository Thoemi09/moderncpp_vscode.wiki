Language servers provide language-specific smarts and communicate them to clients (usually IDEs or editors).

Their main task is to perform static code analysis:

- highlight semantic and stylistic problems in our code
- help with refactoring, renaming symbols
- help with formatting
- code completion
- enforce good coding practices
- and more.  

There are two widely used C++ language servers for VS Code:

- Microsoft's C/C++ extension and
- **clangd**.

We will focus only on **clangd** in the following.

# Install the extension

To install/enable the extension, follow the same steps as in the previous sections.

<img width="955" alt="clangd_ext" src="https://github.com/user-attachments/assets/268337d8-d992-46dd-96a9-57f322b8523e" />

# Settings

You can check the available settings for **clangd** by running `>Preferences: Open Settings (UI)` and going to the `Extensions` menu.

The only settings the author uses are

```JSON
"clangd.path": "/opt/homebrew/opt/llvm/bin/clangd",
"clangd.arguments": [
    "--header-insertion=never"
],
```

The first one is important. 
It tells the extension where it can find the _clangd_ executable.

The second one is not essential.
It prevents _clangd_ from inserting missing header files.

# Get started

The only thing **clangd** needs is the `compile_commands.json` file.
Since this is already generated automatically by **CMake Tools** and copied into the source directory, we are good to go without any
further work.

> **Note**: Here the **CMake Tools** setting `"cmake.copyCompileCommands": "${sourceDirectory}/compile_commands.json"` becomes important!

<img width="1579" alt="compilation_database" src="https://github.com/user-attachments/assets/492d6b15-0607-40ab-8e9d-a87d2c0ce650" />

# Some useful features

## Hover over symbols

To check that **clangd** is working as expected, you can go to the source code `./src/linalg.cpp` and hover over the symbol `nda::matrix`.
You should see something like

<img width="1623" alt="clangd_hover" src="https://github.com/user-attachments/assets/30daaf9d-0b23-4999-b306-5d5e21d92902" />

**clangd** provides information on symbols when you hover over them. This can especially be helpful if you are not sure of what type a certain variable is.

## Go To Definition

Another useful feature is the _Go To Definition_ command.

To test it out, 

- Right click on the `matrix` part of `nda::matrix`
- Click _Go To Definition_

This will bring you to the source code line, where `nda::matrix` is defined:

<img width="1623" alt="clangd_go_to_def" src="https://github.com/user-attachments/assets/c4a55588-9b16-4027-aa94-9eaf5c322b13" />

As you can see, **clangd** is even aware of the contents of external libraries as long as they are properly linked and included in the project (for our toy repository, it is enough to use `target_link_libraries` in the `./src/CMakeLists.txt` file).

## Rename Symbol

Another powerful tool is _Rename Symbol_.

Suppose we want to rename the library function `print_lib_info` to `print_info`:

- Go to `./include/linalg/linalg.hpp`
- Right click on `print_lib_info` and select _Rename Symbol_
- Type `print_info` in the pop up window and press `Cmd+Enter` to see the preview

The _Refactor Preview_ lists all the changes it will make.
If we click on one of them, it will show us a `diff`:

<img width="1623" alt="clangd_refactor_preview" src="https://github.com/user-attachments/assets/042458eb-2378-4db3-af22-5a3651266c83" />

For educational purposes, let's uncheck the first box (`ex1.cpp`) and click `Apply`.

**clangd** immediately recognizes that something is not right with our code.
The file `./examples/ex1.cpp` is marked in red and opening it shows red error wiggles underneath the `print_lib_info()` call.
To get more information, hover over it:

<img width="1623" alt="clangd_error_wiggles" src="https://github.com/user-attachments/assets/051f1f32-29d9-464a-9479-ab7e05b8de88" />

It tells us that `print_lib_info` does not exist and it even suggests the correct fix for this problem.
You can either manually type the correct function call or apply the suggested `Quick Fix` from the pop up window.

## clang-format

**clangd** uses the _clang-format_ engine to format a file or a selection according to some rules.
The rules are specified in the `./.clang-format` file in the source directory.

To format a file, simply right click anywhere in the file and select _Format Document_. For example

- Before formatting:

<img width="1623" alt="clangd_before_format" src="https://github.com/user-attachments/assets/0620bb54-82bc-4a2c-b01b-64e7baf8e20c" />

- After formatting:

<img width="1623" alt="clangd_after_format" src="https://github.com/user-attachments/assets/21928ded-fe24-4f74-8f2d-7077e061a90f" />

## clang-tidy

**clangd** can also use the linter _clang-tidy_ to point out typical programming errors and bad coding practices.
The checks that _clang-tidy_ performs are specified in the `./.clang-tidy` file in the source directory.

For example, declaring a C-style array will result in the following warning:

<img width="1623" alt="clangd_tidy" src="https://github.com/user-attachments/assets/b10ed6f3-f6c0-47d3-bfbb-63191064f9a1" />
