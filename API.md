Generator

    escodegen.generate(AST[, options]);

options:

* indent: indent string (default is 4 space ('    '))

* base: base indent (default is empty (''))

* parse: Mozilla Parser API compatible parse function. If it is provided, generator try to use 'raw' representation. See [esprima raw information](http://code.google.com/p/esprima/wiki/API)