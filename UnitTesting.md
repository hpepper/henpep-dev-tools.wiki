# Introduction

## References

* http://stackoverflow.com/questions/7922289/googletest-vs-cppunit-the-facts
* https://en.wikipedia.org/wiki/List_of_unit_testing_frameworks#C.2B.2B
* https://github.com/google/googletest
* http://cxxtest.com/
* http://gamesfromwithin.com/exploring-the-c-unit-testing-framework-jungle#cxxtest
* http://www.testdriven.com/
* QuickCheck
  * https://github.com/grogers0/CppQuickCheck
  * https://github.com/emil-e/rapidcheck
* Static analysis
  * https://en.wikipedia.org/wiki/List_of_tools_for_static_code_analysis
    * https://en.wikipedia.org/wiki/Coccinelle_%28software%29

## Tools

* Unit test
* QuickCheck
* coverage
* reporting
  * Corberture
  * TestNG

### CxxTest

* [CxxTest](http://cxxtest.com/)

### gcov

* [](https://gcc.gnu.org/onlinedocs/gcc/Invoking-Gcov.html)
* [](http://gcovr.com/)
* [](http://gcovr.com/guide.html)

gcovr -r . --xml-pretty

gcovr -r . -s --exclude *.h --exclude runner.cpp

## Troubleshooting

### Troubleshooting cxxtest

#### expected initializer before ‘suite_ParserTestSuite’

There was a ';' missing at the end of the 'Class' definition in the .h file.
