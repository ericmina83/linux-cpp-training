# Week 0: Set up the environment

## Host an linux with docker

## Check environment

## Declaration vs Definition

A declaration just says something exists, like its name and type. And we usually use `extern` before it.
A definition is the real thing tha be created.

## About Google Test

Google test is a testing framework to let you write assert function to run your unit test.

1. vs `ctest`: `ctest` is a test runner, it will runs the executable and checks the exit code.
2. vs `gdb`: `gdb` is for debugging, it let you pause your program, step through lines and looks at variables while it runs.

### How Google Test work

You can build your functions as a library and let the test file include it.

After you write a test file, the `MACRO` `TEST` will be include by `gtest_main.cc` which is the main function of testing.

So you don't need to write main function in your test cpp.

## How to build

### 1. Install the cmake

Before you install CMake with Homebrew, you need a compiler.

So you have to run following line to get the clang.

```sh
xcode-select --install
```

> Btw, on macOS, `gcc` actually runs `clang`

After you install the `clang`, use `brew` to install cmake.

```sh
brew install cmake
```

### 2. Write the CMakeLists

1. Write `cmake_minimum_required` to declare which cmake version you want to use. (like `node.js` version)
2. Write `project` to declare the name you want to use for this project.
3. Use `add_executable` to create an executable target.
4. Use `target_sources` to add the sources to target.

> 1. CMake have no commas, so it uses spaces or new lines to separate things.
> 2. The target can be a kind of artifact. For example this target could be an executable or a library, so its kind of artifact could only be one of them.

### 3. Write you cpp

### 4. Run build command

```sh
cmake -S . -B build
```

1. `-S`: Where your source is.
2. `-B`: The build folder.

```sh
cmake --build build
```

> The second build is the build folder. So if your build folder named `output`, change it to `output`.