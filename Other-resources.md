In this page you can find different resources, like source code, snippets that will help you debugging your serialized data, tools...

If you have any other example or more snippets, please add them here.

## Page contents
- [Examples](#examples)
	- [Sandbox.cpp](#sandboxcpp)
- [Useful snippets](#useful-snippets)
	- [Memory dump](#memory-dump)
- [Tools](#tools)

## Examples
### [Sandbox.cpp](https://github.com/marcizhu/Cereal/blob/master/Sandbox/Sandbox.cpp)
The following code is what we used to test and develop the library. The full source code can be found [here](https://github.com/marcizhu/Cereal/blob/master/Sandbox/Sandbox.cpp)
```cpp
int main()
{
	Cereal::Buffer dest(1024);

	int data[4] = { 1, 2, 3, 4 };

	Cereal::Database* db = new Cereal::Database("Database name");
	Cereal::Database* db2 = new Cereal::Database("Second database");

	db->addObject(new Cereal::Object("Object name"));
	db2->addObject(new Cereal::Object("Test object"));

	db->getObject("Object name")->add(new Cereal::Array("Array name", data, 4));
	db->getObject("Object name")->add(new Cereal::Field("Field name", std::string("test!")));
	db2->getObject("Test object")->add(new Cereal::Field("xpos", 3.141592f));

	Cereal::Header header;

	header.add(db);
	header.add(db2);
	header.write(dest);

	dest.shrink();

	dest.writeFile(std::string("test.db"));

	Cereal::Header header2;

	dest.setOffset(0);

	header2.read(dest);

	//float ret = header2.getDatabase("Second database")->getObject("Test object")->getField("xpos")->getValue<float>();

	std::string ret = header2.getDatabase("Database name")->getObject("Object name")->getField("Field name")->getValue<std::string>();

	printf("%s", ret.c_str());

	delete db;
	delete db2;

	while (1) { Sleep(1000); }

    return 0;
}
```

## Useful snippets
### Memory dump
This snippet was really useful for us. It helped a lot on the debugging process, because it dumps a chunk of memory in hexadecimal and also prints out the characters, just like a hex editor. Unlike a hex editor, it outputs the printable characters in a different color, like so:
![Snippet1](https://raw.githubusercontent.com/marcizhu/Cereal/master/wiki/dump-snippet.png)

The code is the following:
```cpp
#include <Windows.h>
#include <stdio.h>

#include <Cereal.h>

void gotoxy(int x, int y)
{
	CONSOLE_SCREEN_BUFFER_INFO SBInfo;
	GetConsoleScreenBufferInfo(GetStdHandle(STD_OUTPUT_HANDLE), &SBInfo);

	COORD dwPos;
	x > 0 ? dwPos.X = x : dwPos.X = SBInfo.dwCursorPosition.X;
	y > 0 ? dwPos.Y = y : dwPos.Y = SBInfo.dwCursorPosition.Y;
	SetConsoleCursorPosition(GetStdHandle(STD_OUTPUT_HANDLE), dwPos);
}

void setConsoleColor(int color)
{
	SetConsoleTextAttribute(GetStdHandle(STD_OUTPUT_HANDLE), color);
}

void dump(const void* object, unsigned int size, int color = 0x03)
{
	byte* x = (byte*)object;
	std::vector<byte> data;

	for (unsigned int i = 1; i <= size; i++)
	{
		x[i - 1] >= 32 ? x[i - 1] < 127 ? setConsoleColor(color) : setConsoleColor(0x07) : setConsoleColor(0x07);

		printf("%02X ", x[i - 1]);
		data.push_back(x[i - 1]);

		if (((i % 16 == 0) && (i > 0)) || (i == size))
		{
			gotoxy(64, -1);

			for (byte chars : data)
			{
				chars >= 32 ? chars < 127 ? setConsoleColor(color) : setConsoleColor(0x07) : setConsoleColor(0x07);
				chars >= 32 ? chars < 127 ? printf("%c", chars) : printf(".") : printf(".");
			}

			data.clear();
		}
	}

	printf("\n\n");
	setConsoleColor(0x07);
}
```
The way you should use this code is by doing:
```cpp
dump(pointer, size, color);
```
The `color` parameter is optional. The one shown in the picture is the default color.

If you want to dump the contents of a buffer you can use this:
```cpp
dump(buffer.getStart(), buffer.getSize()); // Dumps the whole buffer
dump(buffer.getStart(), buffer.getOffset()); // Only dumps the modified content of the buffer
```

## Database examples
### Example 1 ([Cereal.db](https://github.com/marcizhu/Cereal/blob/master/wiki/cereal.db))
#### HxD View
![HxD View](https://github.com/marcizhu/Cereal/blob/master/wiki/cereal.JPG)

### Example 2 ([secretmessage.db](https://github.com/marcizhu/Cereal/blob/master/wiki/secretmessage.db))
#### HxD View
![HxD View](https://github.com/marcizhu/Cereal/blob/master/wiki/secretmessage.JPG)

### Example 3 ([level.db](https://github.com/marcizhu/Cereal/blob/master/wiki/level.db))
#### HxD View
![HxD View](https://github.com/marcizhu/Cereal/blob/master/wiki/level.JPG)

### Example 4 ([test.db](https://github.com/marcizhu/Cereal/blob/master/wiki/test.db))
#### HxD View
![HxD View](https://github.com/marcizhu/Cereal/blob/master/wiki/test.JPG)


## Tools
Coming soon.