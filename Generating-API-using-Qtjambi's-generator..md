[Official manual](https://qt.gitorious.org/qt-jambi/pages/BuildingFromGit#Building+Qt+Jambi+on+Linux)

Clone qtjambi's repository from `git://gitorious.org/qt-jambi/qtjambi-community.git`. Install some version from qt sources from [here](http://qt.nokia.com/downloads/) or here [here](ftp://ftp.qt.nokia.com/qt/source/) (you will need `qt-everywhere-opensource-src*` files). That compile it.

In directory `qtjambi-community` execute `ant generator`. If no errors that generator will be compiled.

I think that you will find generator executable in qtjambi-community/generator. Execute with these parameters.

    ./generator \
        --phonon-include=$QTDIR/include/phonon \
        --qt-include-directory=$QTDIR//include \
        --qt-lib-directory=$QTDIR/lib \
        --input-directory=. \
        --output-directory=../build/generator/out \
        ./targets/qtjambi_masterinclude.h \
        ./targets/build_all.xml \
        --ast-to-xml > location_of_xml_file_for_lablqt.xml

Also you can skip some Qt headers and don't generate API for them. Use files like `targets/build_all.xml` and `targets/qtjambi_masterinclude.h`.