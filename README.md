## 💻 LukaUTE IDE

LukaUTE includes a custom graphical IDE built with Python and Tkinter.

The IDE is designed to make creating and compiling LukaUTE programs easier.

### IDE Features

- **Project Explorer** – Browse project folders and files.
- **File Management** – Create, rename, and delete files and folders.
- **Editor Tabs** – Open multiple source files at the same time.
- **Syntax Highlighting** – Highlight supported programming-language keywords.
- **Build** – Compile source files using the LukaUTE compiler.
- **Run** – Experimental integration with the LNX Virtual Machine.
- **Build Output** – Display compiler messages and errors.
- **Save Files** – Save your source code.

### How the IDE Works

The IDE uses the following components:

| Component | Purpose |
|---|---|
| Python | IDE implementation |
| Tkinter | Graphical user interface |
| `llnx.py` | LukaUTE language compiler |
| LNX1 | Custom bytecode format |
| `lnx.c` | LNX Virtual Machine source |

### Starting the IDE

Install Tkinter:

```bash
sudo apt install python3-tk
```

Navigate to the IDE directory:

```bash
cd LukaUTE-GUI-IDE
```

Start the IDE:

```bash
python3 main.py
```

### Creating Your First Project

1. Open the IDE.
2. Select **Open Project**.
3. Choose your project folder.
4. Create a new source file.
5. Write your program.
6. Save the file.
7. Press **Build** to compile it.
8. Check the Build Output panel for errors.

The Run feature depends on the LNX Virtual Machine being available and correctly configured.

---

## 🚀 LukaUTE C++-Like Programming Language

LukaUTE includes an experimental programming language with syntax inspired by C++.

The language is compiled into the custom **LNX1 bytecode format**.

It is not full C++. Only the language features implemented by the compiler are supported.

### Example Program

Create a file named:

```text
hello.cpp
```

Example:

```cpp
int main() {
    print("Hello from LukaUTE!");

    return 0;
}
```

This example demonstrates the basic structure of a program.

### GUI Programming

The language also has experimental GUI-related syntax.

Example:

```cpp
int main() {

    Window window;

    window.setPosition(100, 100);
    window.setSize(500, 350);
    window.setBackground("#202020");

    Label title;

    title.setPosition(30, 30);
    title.setText("Welcome to LukaUTE!");

    Button button;

    button.setPosition(30, 100);
    button.setText("Click Me");

    button.onClick([] {
        print("Button clicked!");
    });

    return 0;
}
```

This example illustrates the intended GUI syntax. Actual support depends on the compiler and runtime implementation.

### Supported Language Features

The experimental compiler supports a subset of:

- `int main()`
- Integer values
- Arithmetic operations
- Conditional jumps
- Basic control flow
- `print()`
- `Window`
- `Label`
- `Button`
- Basic GUI properties
- Experimental button callbacks

### Compilation Process

The programming workflow is:

```text
Source Code (.cpp)
       |
       v
  llnx.py Compiler
       |
       v
  LNX1 Bytecode
       |
       v
    .lnx File
       |
       v
  LNX Virtual Machine
       |
       v
 Program Execution
```

### Bytecode Format

LukaUTE uses its own bytecode format called **LNX1**.

The VM has instructions for operations including:

- HALT
- PRINT
- PUSH32
- Arithmetic
- JMP
- JZ
- CLEAR
- PIXEL
- RECT
- LINE
- TEXT
- BUTTON
- ONCLICK
- RET

### Important

The LukaUTE language is under development.

It is inspired by C++ but does not currently support the complete C++ standard, STL, classes, templates, or all standard C++ syntax.

The IDE, compiler, bytecode format, and virtual machine are separate components of the project.
