A very general XML file `aaa.xml` exists in repositry. It contains representation of types from QtCore and QtGui libraries. But more classes need more time to compile lablqt. So, I've write a tool to simplify XML files.

Compile xmltool and do something like that

    cd xmltool
    lst="QPushButton Qt"
    ./main.opt -in ../aaa.xml -out ../for_test5.xml $lst

`-in` sets the source XML file to simplify.

`-out` is output XML file.

Next arguments contain types which will be included to result XML. `Qt` is subnamespace which contains many enum declarations. QPushButton is a button class (all base classes of QPushButton will be included too).

N.B. This simplifier is not very powerful. It scans only childs of root node (because most classes are defined there).