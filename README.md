#  Kanban CLI

<p align="center">
  <b>A lightweight, fast and terminal-based Kanban task management tool built with C++.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Build-CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Cross--Platform-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Interface-CLI-black?style=for-the-badge&logo=windowsterminal&logoColor=white" />
</p>

---

## 📖 Overview

**Kanban CLI** is a lightweight command-line task management application designed to help developers organize tasks and manage workflows directly from their terminal.

Inspired by the Kanban methodology, it provides a simple interface for managing tasks without requiring a graphical application or browser.

Whether you're managing development tasks, tracking personal projects or organizing your daily workflow, Kanban CLI provides a straightforward terminal-based experience.

## ✨ Features

- **Task Management:** Add and delete tasks directly from the command line.
- **Board Visualization:** Display the current Kanban board.
- **Configuration:** Configure application settings through the CLI.
- **Lightweight:** Minimal terminal-based interface.
- **Fast Execution:** Built with C++ for efficient execution.
- **Developer Friendly:** Simple commands designed for terminal workflows.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| C++ | Core application development |
| CMake | Build system and project configuration |
| MSVC | Microsoft C++ compiler |
| GCC / G++ | GNU C++ compiler |
| Terminal / CLI | User interaction |

### Technology Badges

<p>
  <img src="https://skillicons.dev/icons?i=cpp,cmake,visualstudio,linux,windows" alt="Technology Stack" />
</p>

## 📸 Application Preview

<p align="center">
  <img src="https://github.com/user-attachments/assets/a3cce4ae-b58d-46df-9901-4c3682e9569e" alt="Kanban CLI Application Preview" width="786" />
</p>

## ⚙️ Installation & Setup

### Prerequisites

Before building the project, make sure you have the following installed:

- C++ compiler (GCC/G++ or MSVC)
- CMake
- Git

**Check your installations:**

```bash
g++ --version
cmake --version
git --version
```

For Windows users, you can install Visual Studio with the Desktop Development with C++ workload.

For Linux users, install GCC/G++ and CMake using your distribution's package manager.

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Navigate to the Project

```bash
cd kanban-tool
```

### 3. Create a Build Directory

```bash
mkdir build
```

### 4. Configure the Project

```bash
cmake -S . -B build
```

### 5. Build the Application

```bash
cmake --build build --config Release
```

## 🚀 Usage

After successfully building the project, run the executable from the appropriate build output directory.

### Available Commands

| Command | Description |
|---|---|
| `kanban-tool show` | Display the current Kanban board |
| `kanban-tool add "Task"` | Add a new task |
| `kanban-tool configure` | Configure application settings |
| `kanban-tool delete 2` | Delete a task using its ID |

### Examples

**Display the current board**

```bash
kanban-tool show
```

**Add a new task**

```bash
kanban-tool add "Implement new feature"
```

**Configure application settings**

```bash
kanban-tool configure
```

**Delete a task**

```bash
kanban-tool delete 2
```

> Note: The commands above assume the executable is available in your system PATH. Otherwise, run it using its relative or absolute executable path.

## 📁 Project Structure

```text
kanban-tool/
│
├── CMakeLists.txt
├── src/
│   └── ...
├── include/
│   └── ...
├── build/
│
└── README.md
```

*The directory structure above is illustrative. Adjust it to match the actual repository.*

## 🏗️ Build Configuration

This project uses CMake to manage the compilation process.

To generate a Debug build:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

To generate a Release build:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

## 🛣️ Future Improvements

Potential enhancements for the project:

- [ ] Support task status management (To Do, In Progress, Done).
- [ ] Add task priorities and due dates.
- [ ] Implement task search and filtering.
- [ ] Add persistent local task storage.
- [ ] Support task editing.
- [ ] Add interactive terminal navigation.
- [ ] Introduce JSON-based import and export.
- [ ] Add automated unit testing.

## 🤝 Contributing

Contributions, suggestions and bug reports are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Commit your changes.
5. Open a Pull Request.

## 📄 License

This project is open source. Add your chosen license (for example, MIT) to the repository if you intend to distribute it under that license.

---

<p align="center">
  <b>Built with C++ ❤️</b>
  <br/>
  <i>Manage tasks. Organize workflows. Stay productive.</i>
</p>
