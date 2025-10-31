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

<img alt="clangd_installed" src="https://github.com/user-attachments/assets/657c1896-f751-4629-889d-75cb6424a86e" />

# Settings

You can check the available settings for **clangd** by running `>Preferences: Open Settings (UI)` and going to the `Extensions` menu.

The only settings the author uses are

```JSON
"clangd.path": "/opt/homebrew/opt/llvm/bin/clangd",
"clangd.arguments": [
    "--header-insertion=never"
]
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

<img alt="clangd_compile_commands" src="https://github.com/user-attachments/assets/8b9b2aac-ed59-4b49-9ba3-406aaa9245fe" />

# Some useful features

## Hover over symbols

To check that **clangd** is working as expected, you can go to the source code `./src/linalg.cpp` and hover over the symbol `nda::matrix`.
You should see something like

<img alt="clangd_hover" src="https://github.com/user-attachments/assets/02514e06-76af-430e-8b3c-21649b1a3ee6" />

**clangd** provides information on symbols when you hover over them. This can especially be helpful if you are not sure of what type a certain variable is.

## Go To Definition

Another useful feature is the _Go To Definition_ command.

To test it out, 

- Right click on the `matrix` part of `nda::matrix`
- Click _Go To Definition_

This will bring you to the source code line, where `nda::matrix` is defined:

<img alt="clangd_go_to_def" src="https://github.com/user-attachments/assets/9479ebbb-3bae-4822-9815-2432ca5ca45e" />

As you can see, **clangd** is even aware of the contents of external libraries as long as they are properly linked and included in the project (for our toy repository, it is enough to use `target_link_libraries` in the `./src/CMakeLists.txt` file).

## Rename Symbol

Another powerful tool is _Rename Symbol_.

Suppose we want to rename the library function `print_lib_info` to `print_info`:

- Go to `./include/linalg/linalg.hpp`
- Right click on `print_lib_info` and select _Rename Symbol_
- Type `print_info` in the pop up window and press `Cmd+Enter` to see the preview

The _Refactor Preview_ lists all the changes it will make.
If we click on one of them, it will show us a `diff`:

<img alt="clangd_rename_preview" src="https://github.com/user-attachments/assets/6c80d409-3172-4720-9632-037787c32262" />

For educational purposes, let's uncheck the first box (`ex1.cpp`) and click `Apply`.

**clangd** immediately recognizes that something is not right with our code.
The file `./examples/ex1.cpp` is marked in red and opening it shows red error wiggles underneath the `print_lib_info()` call.
To get more information, hover over it:

<img alt="clangd_rename_error" src="https://github.com/user-attachments/assets/428e9f8e-35a8-47a6-a7a9-94109064ef11" />

It tells us that `print_lib_info` does not exist and it even suggests the correct fix for this problem.
You can either manually type the correct function call or apply the suggested `Quick Fix` from the pop up window.

## clang-format

**clangd** uses the _clang-format_ engine to format a file or a selection according to some rules.
The rules are specified in the `./.clang-format` file in the source directory.

To format a file, simply right click anywhere in the file and select _Format Document_. For example

- Before formatting:
<img alt="clangd_before_format" src="https://github.com/user-attachments/assets/b67fc3e0-8774-4992-b999-067fe6476637" />

- After formatting:

<img alt="clangd_after_format" src="https://github.com/user-attachments/assets/4bf83d13-b9be-4d15-8a20-ba2d5ba6246c" />

## clang-tidy

**clangd** can also use the linter _clang-tidy_ to point out typical programming errors and bad coding practices.
The checks that _clang-tidy_ performs are specified in the `./.clang-tidy` file in the source directory.

For example, declaring a C-style array will result in the following warning:

<img alt="clangd_clang_tidy" src="https://github.com/user-attachments/assets/b9c48f10-965a-42cb-ac06-aad567fb25dc" />
