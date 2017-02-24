# 1. Installation and Usage

There is no installation required. The only requirement is that you use a C++11 compiler. It does not work with older versions. You can try it with C++14, but there is no guarantee that you won't run into compilation errors. So, I don't recommend it.

To use this library, you can either clone the repository and copy the header and source files into your code directory. Or you can simply download the files alone.

After, you do this, use the following commands to create an archive file.
```
$ g++ -std=c++11 -c MathFuncsLib.cpp
$ ar rvs MathFuncsLib.a MathFuncsLib.o
```
This creates an archive file `MathFuncsLib.a`

In your source code, include the `MathFuncsLib.h` file. Here is a sample file
```
//main.cpp

#include <iostream>
#include "MathFuncsLib.h"

int main() {
  std::cout << "Hello World" << std::endl;
  return 0;
}
```
You can now compile the file to make sure you have done this properly. To compile
```
$ g++ -std=c++11 main.cpp MathFuncsLib.a
```
This should compile and run without any errors. If you encounter any compilation errors, then you have not followed the instructions properly. Repeat them again correctly and test it.