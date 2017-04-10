Databases are made up of [[objects|Objects]], up to 65536 of them, and each one can have up to 65536 [[fields|Fields]] and 65536 [[arrays|Arrays]].  
They are a good choice to store game data, settings...

## Using databases
Databases can be found inside `src/Database.h`, but `Cereal.h` should be included instead to prevent any compilation issues.

We can easily create a database like so:
```cpp
Cereal::Database* myDatabase = new Cereal::Database("Database name");
```
And that's all, we've just created a database with the name `Database name`!

Now it's time to add [[objects|Objects]] to our database:
```cpp
Cereal::Object* myObject = new Cereal::Object("Object name"); // Create an object
myObject->addField(new Cereal::Field("Field name", 42)); // Add a field to the object

myDatabase->addObject(myObject); // Add 'myObject' to the database
```
Once our database is filled with our objects, we can then write it into a [[buffer|Buffers]]:
```cpp
myDatabase->write(buffer);
```
We can also read a database by doing:
```cpp
Cereal::Database* otherDatabase = new Cereal::Database; // Create an empty database
otherDatabase->read(buffer); // Read the buffer

Cereal::Object* object = otherDatabase->getObject("Object name"); // Get the object
```
Once a database is read, it will automatically re-create the objects it contained originally, with its fields and its arrays. Isn't it magical?  
If an object is not found inside the database, `Database::getObject()` will return `nullptr`

## Sample code
```cpp
#include <Cereal.h> // Include the library

int main()
{
    Cereal::Buffer buffer(1024); // Create a buffer

    Cereal::Database* myDatabase = new Cereal::Database("Test database"); // Create a database

    Cereal::Object* myObject = new Cereal::Object("Test object");

    // Adding fields to objects
    myObject->addField(new Cereal::Field("Test field", 42)); // Create a field and add it to the object

    // Adding objects to databases
    myDatabase->addObject(myObject); // Add 'myObject' to the database

    // Writing databases
    myDatabase->write(buffer);

    // Reading databases
    Cereal::Database* otherDatabase = new Cereal::Database; // Create another database
    buffer.setOffset(0); // Move the offset of the buffer to the beginning
    otherDatabase->read(buffer); // Read the buffer

    // Getting an object from a database
    Cereal::Object* otherObject = otherDatabase->getObject("Test object");

    // Getting a field and an array from an object
    Cereal::Field* field = otherObject->getField("Test field"); // Get the field
    // Cereal::Field* array = otherObject->getArray("Array name"); // There aren't arrays in our object

    // Free dynamic memory
    delete myDatabase; // Databases will automatically delete all the objects, fields and arrays they contain
    delete otherDatabase;

    return 0;
}
``` 