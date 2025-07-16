This guide explains how to compile and run the simulation code.

### Prerequisites
*   A C++17 compliant compiler (e.g., GCC, Clang)
*   [CMake](https://cmake.org/) (version 3.16+)
*   [OpenMP](https://www.openmp.org/) for parallel execution
*   Python 3 with `numpy` and `matplotlib` for visualization

#### macOS Specific Prerequisite
The default Apple Clang compiler does not support OpenMP. You must install a full-featured compiler using [Homebrew](https://brew.sh/):
```bash
brew install llvm
```

### Compilation
The project uses CMake to generate a build system.

1.  **Clone the repository:**
    ```bash
    git clone <your-repo-url>
    cd <your-repo-name>
    ```

2.  **Create a build directory:**
    ```bash
    mkdir build
    cd build
    ```

3.  **Configure the build with CMake.**
    *   **On Linux:**
        ```bash
        cmake ..
        ```
    *   **On macOS (crucial step):** You must point CMake to the Homebrew compiler.
        ```bash
        CC=/opt/homebrew/opt/llvm/bin/clang CXX=/opt/homebrew/opt/llvm/bin/clang++ cmake ..
        ```

4.  **Compile the code:**
    ```bash
    cmake --build .
    ```
    An executable named `fci_solver` will be created in the `build` directory.