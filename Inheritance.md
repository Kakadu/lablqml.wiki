This is description of how inheritance for C++ widgets should work in OCaml.
Below we deal with protected method void ``QWidget::keyPressEvent(QKeyEvent*)``.
What we want from inheritance mechanism?
1. If method is not overriden, everything will work as without inheritance.
2. If method is overriden in OCaml, methods from C++ should know about it.

Take a look at simplified class QWidget:

    class QWidget {
    protected:
      virtual void keyPressEvent(QKeyEvent*);
    }

Let's create QWidget_twin class for overriding method ``keyPressEvent``.

    class QWidget_twin: public QWidget {
    public:
       virtual void keyPressEvent(QKeyEvent* ) { ... }
    };
Also we will add method ``call_super_keyPressEvent``  for executing default realisation:

    virtual void call_super_keyPressEvent(QKeyEvent * ev) {
      QWidget::keyPressEvent(ev);
    } 
OCaml values ``stub_keyPressEvent: qWidget -> qKeyEvent -> unit`` and ``stub_super_keyPressEvent:qWidget -> qKeyEvent -> unit`` will execute methods ``QWidget_twin::keyPressEvent`` and ``QWidget_twin::call_super_keyPressEvent`` accordingly.

Now we will define base class in OCaml:

    class qWidget me = object
      method handler = me
      method keyPressEvent e = stub_super_KeyPressEvent me e 
    end
We use such body of keyPressEvent because default realisation in OCaml should execute default realisation in C++.
Now define another class

    class mywidget me = object
      inherit qWidget me as super
      method handler = me
      method keyPressEvent e =  print_endline "inerited realisation"
    end

The last step is to explain C++ to check if method is inherited in OCaml. If true than call OCaml realisation else execute default realisation.

    class QWidget_twin : public QWidget {
    public:
      virtual void keyPressEvent(QKeyEvent*) {
        // grab OCaml object and execute method keyPressEvent from OCaml object
      }
    };

If method is overriden that new realisation will be executed else value ``stub_super_keyPressEvent`` will be executed and ``QWidget_twin::call_super_keyPressEvent`` after that.

P.S. Applouses for gds who has generated many ideas about implementing inheritance this way.