**Cereal** (pronounced *Serial*) is a serialization library written by [raresica1234](https://github.com/raresica1234) and [marcizhu](https://github.com/marcizhu). The library is based on [TheCherno](https://github.com/TheCherno)'s serialization library for Java. The library is really simple and fully customizable to fit all your needs.

## Resources
- [Introduction](#introduction)
- API Reference
- [Download and install](#download-and-install)
- [Supported environments](#supported-environments)

## Introduction
**Cereal** allows you to read and write serialized data from  both memory and files, so you can store anything your program needs into a single file.

The main purpose of this library was to be used in games to store player data and make multiplayer support much easier, but it can be used for any pupose.

## Download and install
To use the library, download this repository and add the header files inside `Cereal/Cereal` to your project. You should have the following ítems:
- `Cereal.h`
- `src/Array.h`
- `src/Buffer.h`
- `src/Database.h`
- `src/Field.h`
- `src/Header.h`
- `src/Internal.h`
- `src/Object.h`
- `src/Reader.h`
- `src/Writer.h`

Once all those files are linked to your project, now you only have to include `Cereal.h` and start using it! All the clases are inside the namespace `Cereal`, so you might consider adding a `using namespace Cereal;` on the top of your code.

## Supported environments
The library was entirely made in Microsoft Visual Studio 2015 Community Edition, but it should work in any other environment, as it only uses staandard C++ code. If you have tested it in other environments, please edit this page.
