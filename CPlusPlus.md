std::list<MyClass> : The add operation will instantiate a new MyClass, then copy in the data from the class instance that was to be added.

# File operations

#### Open file for write

```
std::ofstream cFile;
cFile.open("myfile.txt");
cFile << "Test text line" << std::endl;
cFile.close();
```


# Troubleshooting

#### error: aggregate ‘std::ofstream cFile’ has incomplete type and cannot be defined
https://stackoverflow.com/questions/1057287/ofstream-error-in-c

Use: #include <fstream>
