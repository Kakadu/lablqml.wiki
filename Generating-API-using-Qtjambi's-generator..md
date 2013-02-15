Clone qtjambi's repository from `git://gitorious.org/qt-jambi/qtjambi-community.git`. Install some version from qt sources and compile it.

In directory `qtjambi-community` execute `ant generator`. If no errors that generator will be compiled.

I think you will find generator executable in `qtjambi-community/generator`. Execute with these parameters.

    ./generator \
        --qt-include-directory=$QT5/include \
        --qt-lib-directory=$QT5/lib \
        --input-directory=. \
        --output-directory=../build/generator/out \
        ./targets/qtjambi_masterinclude.h \
        ./targets/build_all.xml \
        --ast-to-xml > ../../ocaml/lablqt/qt5-gui.xml

You are free to hack files `./targets/qtjambi_masterinclude.h` and `./targets/build_all.xml` to reduce number of classes to generate.