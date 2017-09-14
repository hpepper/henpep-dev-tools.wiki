std::list<MyClass> : The add operation will instantiate a new MyClass, then copy in the data from the class instance that was to be added.

# File operations

#### Open file for write


std::ofstream cFile;
cFile.open("myfile.txt");
cFile << "Test text line" << std::endl;
cFile.close();