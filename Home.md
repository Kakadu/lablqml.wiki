Welcome to the lablqt wiki!

[[Creating-user's-slots]]

[[Type-safe-connection-from-signals-to-slots]]

[[Generating-API-using-Qtjambi's-generator.]]

[[Simplifing-XML-files-with-API]]

[[Inheritance]]

### FAQ
1. Why generator depends on JaneStreet's core and core_extended?

    Ermine says that she has never seen any useful library that depends on js's core. :-)
Also I want to receive experience of using this library and report it maybe in #ocaml@conference.jabber.ru.

2. Why doesn't anything work?!

    At the moment, lablqt is actually is something resembling a frozen state, because a problem arose, out of the kind that are somewhat hard to deal with. At the moment, it is not possible to inherit from some abstract Qt/C++ classes, due to pure virtual methods which aren't transportable easily to the OCaml runtime, which essentially forbids the use of such classes in OCaml and ruins the binding's transparency.
    Any helpful feedback on the problem is much welcome, though.