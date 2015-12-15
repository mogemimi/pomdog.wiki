## C++ Coding Style

We don't have any explicit C++ coding standards.
Alternatively Pomdog use [ClangFormat](#how-to-use-clangformat) so please see [ClangFormat file](https://github.com/mogemimi/pomdog/blob/master/.clang-format) for details about basic coding style of this project.

If you would like to contribute and submit pull request, you don't need to worry about some trivial style (e.g. asterisk `*` and ampersand `&` position with `const` in function declaration). We just want things to work automatically (such as Clang Format), so feedback and contributors are very welcome!

In general you should follow the widely used coding standards, such as the followings:

* [LLVM Coding Standards](http://llvm.org/docs/CodingStandards.html)
* [Google C++ Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.html)

And the following links will help you write C++:

* [C++ Core Guidelines](https://github.com/isocpp/CppCoreGuidelines)
* [Bjarne Stroustrup's C++ Style and Technique FAQ](http://www.stroustrup.com/bs_faq2.html)

If you need further information, please visit:

* [Blender Coding Style](http://wiki.blender.org/index.php/Dev:Doc/Code_Style)
* [Blink Coding Style Guidelines](http://www.chromium.org/blink/coding-style)
* [Inkscape Coding Style](https://inkscape.org/en/develop/coding-style/)
* [Mozilla Coding Style](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Coding_Style)
* [Qt - API Design Principles](https://wiki.qt.io/API_Design_Principles)
* [WebKit Coding Style Guidelines](https://www.webkit.org/coding/coding-style.html)

## How to Use ClangFormat

### Install ClangFormat using Homebrew

```shell
brew install clang-format
```

### Run ClangFormat

From the root of your engine directory, run the following at command line:

```shell
clang-format path/to/filename.cpp
```

To edit a file, use `-i` option:

```shell
clang-format -i path/to/filename.cpp
```

### See also

For more information about clang-format, please see:

* <http://clang.llvm.org/docs/ClangFormat.html>
* <http://clang.llvm.org/docs/ClangFormatStyleOptions.html>

## How to Use Code Refactoring Tool

```shell
cd pomdog
python tools/refactor_sources.py experimental/
python tools/refactor_sources.py include/
python tools/refactor_sources.py src/
```