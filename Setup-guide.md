To use the library, you first have to download [this repository](http://github.com/marcizhu/Cereal) and add the header files inside `Cereal/Cereal` to your project. You should have the following items:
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

Then, you need to link those file into your project. To do so, add the header files into the include path of your program. In Visual Studio 2015 this is done inside the *Project paths* page inside the project settings.

Once all those files are linked to your project, now you only have to include `Cereal.h` and start using it! All the clases are inside the namespace `Cereal`, so you might consider adding a `using namespace Cereal;` on the top of your code.

Pretty simple, right?