# The Graph Spec Language

CnC-OCR uses a graph specification file to generate a lot of the scaffolding code needed to interface CnC with the OCR runtime. It also uses the graph spec to generate some stub code for the user's CnC step functions. This page explains the ASCII representation used for this declarative specification.

## Structure

All CnC graph specifications should have the following structure:

* Begins with an optional _«context»_ declaration
* Zero or more _«item-collection»_ declarations
* One or more _«function-io»_ declarations

## Syntax

### Comments and Whitespace

The graph spec supports C-style block comments (`/* ... */`) and C++-style line comments (`// ...`). Whitespace is not significant since all declarations are terminated a sentinal (e.g. `;` or `,`).

### Context

The _«context»_ begins with the identifier `$context`, followed by a pair of braces `{ }` containing some field declarations in the host-language's syntax (C), and ends with a semicolon. Here's an example:

    $context {
        int a, b, c;
        double x, y, z;
    };

### Item Collection Declarations

Each _«item-collection»_ has the following general structure:

`[` _«data-type»_ _«collection-name»_ `:` _«tag-id0»_`,` _«tag-id1»_`,` ... `]` `;`

The _«data-type»_ _«collection-name»_ portion of the declaration should just look like a variable declaration in the host language. The current version should support most C types. However, there are a few cases that will not work, such as function pointers. If you have a complex data type you might consider using a `typedef` in your application's _AppName_defs.h_ file, and used the type alias in the graph spec. To declare an array of some item type, simply use a pointer. The generated CnC-API includes parameters for creating items that contain some _count_ of elements of the type referenced by the pointer.

The portion of the declaration after the colon corresponds to the declaration of the item collection's key shape. We assume that the keys are tuples of integer values (`s64`). The zero-ary tuple can be represented using a pair of empty parentheses `()`. Each tuple component should have a unique identifier. These identifiers are used in the generated API functions related to this collection.

Some examples of item collection declarations:

    [ double *Lkji: i, j, k ];
    [ double ts: x ];
    [ struct timeval startTime: () ];

### Function I/O Declarations

