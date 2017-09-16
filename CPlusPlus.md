std::list<MyClass> : The add operation will instantiate a new MyClass, then copy in the data from the class instance that was to be added.

# File operations

#### Open file for write

```
std::ofstream cFile;
cFile.open("myfile.txt");
cFile << "Test text line" << std::endl;
cFile.close();
```


## XML File

### Tiny XML

```
#include <tinyxml2.h>

int nStatus = m_xmlDoc.LoadFile(sXmlFileNAme.c_str());
if (nStatus == 0) {
  m_xmlRoot = m_xmlDoc.RootElement();
}
```

#### TinyXml Generate list of SubElement content

```
	std::list<std::string> lDataList;

	tinyxml2::XMLElement *xmlChildElement = NULL;

	if (xmlElement != NULL) {
		xmlChildElement = xmlElement->FirstChildElement(sTagName.c_str());
	}
	// From https://stackoverflow.com/questions/7942191/how-to-handle-tinyxml-null-pointer-returned-on-gettext
	while (xmlChildElement != NULL) {

		// This is here to make sure there is valid data in the child element
		if (xmlChildElement->GetText() != NULL) {
			lDataList.push_back(xmlChildElement->GetText());
		} else {
			lDataList.push_back("");
		}
		xmlChildElement = xmlChildElement->NextSiblingElement(sTagName.c_str());
	}

	return (lDataList);
```

# Troubleshooting

#### error: aggregate ‘std::ofstream cFile’ has incomplete type and cannot be defined
https://stackoverflow.com/questions/1057287/ofstream-error-in-c

Use: #include <fstream>
