## Generator

### syntax

    escodegen.generate(AST[, options]);

### options

    {
        format: {
            indent: {
                style: '    ',
                base: 0
            },
            json: false,
            renumber: false,
            hexadecimal: false,
            quotes: 'single',
            escapeless: false,
            compact: false,
            parentheses: true,
            semicolons: true
        },
        parse: null,
        comment: false,
        sourceMap: undefined
    }

* `option.format.indent.style`: Indent string. Default is 4 spaces ('    ').

* `option.format.indent.base`: Base indent level. Default is 0.

* `option.format.json`: Enforce JSON format of numeric and string literals. This option takes precedence over `option.format.hexadecimal` and `option.format.quotes`. Default is false.

* `option.format.renumber`: Try to generate shorter numeric literals than toString() (9.8.1). Default is false.

* `option.format.hexadecimal`: Generate hexadecimal a numeric literal if it is shorter than its equivalents. Requires `option.format.renumber`. Default is false.

* `option.format.quotes`: Delimiter to use for string literals. Accepted values are: 'single', 'double', and 'auto'. When 'auto' is specified, escodegen selects a delimiter that results in a shorter literal. Default is 'single'.

* `option.format.escapeless`: Escape as few characters in string literals as necessary. Default is false.

* `option.format.compact`: Do not include superfluous whitespace characters and line terminators. Default is false.

* `option.format.parentheses`: Preserve parentheses in new expressions that have no arguments. Default is true.

* `option.format.semicolons`: Preserve semicolons at the end of blocks and programs. Default is true.

* `option.parse`: Mozilla Parser API compatible parse function. If it is provided, generator tries to use the 'raw' representation. See [esprima raw information](http://esprima.org/doc/index.html#usage). Default is null.

* `option.comment`: If comments are attached to AST, escodegen is going to emit comments to output code. Default is false.

* `option.sourceMap`, `option.sourceMapRoot` and `option.sourceMapWithCode`: `sourceMap` is the source maps's source filename. If a non-empty string value is provided, generate a source map, using the given string as the filename for the generated source that the source map is associated with. For more information about source map itself, see [source map library document](https://github.com/mozilla/source-map), [V3 draft](https://docs.google.com/document/d/1U1RGAehQwRypUTovF1KRlpiOFze0b-_2gc6fAH0KY0k/edit?hl=en_US&pli=1) and [HTML5Rocks introduction](http://www.html5rocks.com/en/tutorials/developertools/sourcemaps/). Default is `undefined`. `sourceMapRoot` is the source root for the source map (see the [Mozilla documentation](https://github.com/mozilla/source-map)). If `sourceMapWithCode` is truthy, an object is returned from `generate()` of the form: `{ code: .. , map: .. }`.