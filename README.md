# epublib - High-Performance EPUB Library for C++20

A modern EPUB parsing library written in C++20 with zero external dependencies. Provides cross-platform support for Windows, Linux, macOS, Android, and iOS.

## Features

- Dual interface: C API with optional C++ wrapper
- Zero external dependencies: All libraries bundled (miniz, pugixml)
- Cross-platform: Windows, Linux, macOS, Android, iOS
- ABI stable: Compatible with GCC and MSVC ABIs
- Supports static and dynamic linking

## Technical Specifications

- C++20 standard compliance
- Memory pools using `std::pmr::monotonic_buffer_resource`
- Zero-copy XML parsing with pugixml
- Parallel processing with `std::execution::par`
- Header-only core with optional compiled components

## Installation

```bash
git clone https://github.com/MohaIfk/epublib.git
cd epublib
mkdir build && cd build
cmake ..
make
```

## Usage

```cpp
#include <epublib/epublib.hpp>

int main() {
    auto archive = epub_open("book.epub");
    auto book = epub_load_book(archive);
    
    epublib::Book cpp_book(book);
    std::cout << "Title: " << cpp_book.get_title() << "\n";
    
    epub_close(archive);
    return 0;
}
```

## Supported Platforms

- Windows (MSVC, MinGW)
- Linux (GCC, Clang)
- macOS (Clang)
- Android NDK
- iOS

## License

MIT License