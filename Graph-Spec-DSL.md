***:bangbang:
CnC-OCR has been incorporated into the Habanero CnC Framework. Please refer to [habanero-rice/cnc-framework](https://github.com/habanero-rice/cnc-framework) for the latest CnC-OCR source code and documentation.*** 

# The Graph Spec Language

CnC-OCR uses a graph specification file to generate a lot of the scaffolding code needed to interface CnC with the Open Community Runtime (OCR). It also uses the graph spec to generate some skeleton code for the user's CnC step functions. This page explains the ASCII representation used for this declarative CnC graph specification.

## Structure

All CnC graph specifications should have the following structure:

* Begins with an optional _«context»_ declaration
* Zero or more _«item-collection»_ declarations
* Multiple _«function-io»_ declarations

## Syntax

### Comments and Whitespace

The graph spec supports C-style block comments (`/* ... */`) and C++-style line comments (`// ...`). Whitespace is not significant since all declarations are terminated by a sentinal (e.g. `;` or `,`).

### Context

The _«context»_ begins with the identifier `$context`, followed by a pair of braces `{ }` containing some field declarations in the host-language's syntax (C), and ends with a semicolon. Here's an example:

    $context {
        int a, b, c;
        double x, y, z;
    };

The _«context»_ declaration is optional. You can safely leave it out if your application doesn't need to store any parameters in the "global" context for your graph.

### Item Collection Declarations

Item collections are always denoted by square brackets, corresponding to the rectangle representation used for item collections in the graphical CnC representation. Each _«item-collection»_ has the following general structure:

`[` _«data-type»_ _«collection-name»_ `:` _«key-id0»_`,` _«key-id1»_`,` ... `]` `;`

The _«data-type»_ _«collection-name»_ portion of the declaration should just look like a variable declaration in the host language. The current version should support most C types. However, there are a few cases that will not work, such as function pointers. If you have a complex data type you might consider using a `typedef` in your application's _AppName_defs.h_ file, and used the type alias in the graph spec. To declare an array of some item type, simply use a pointer. The generated CnC-API includes parameters for creating items that contain some _count_ of elements of the type referenced by the pointer.

The portion of the declaration after the colon corresponds to the declaration of the item collection's key shape. We assume that the keys are tuples of integer values (`s64`). The zero-ary tuple can be represented using a pair of empty parentheses `()`. Each tuple component should have a unique identifier. These identifiers are used in the generated API functions related to this collection.

Some examples of item collection declarations:

    [ double *Lkji: i, j, k ];
    [ double ts: x ];
    [ struct timeval startTime: () ];

### Function Declarations

Functions include all step functions as well as the pseudo-steps `$initialize` and `$finalize`. Functions are declared with all of their input and output relationships relative to the other collections. Thus, a function declaration is actually a full specification of the I/O relationship for that function relative to the step and item collections declared in the graph. There should be a relationship declared for each item read, each item put, and each step prescribed by an instance of the function.

Function declarations have the following components:

* Declaration of the function, with its _name_ and _tag_.
* An optional *inputs* clause, starting with the `<-` symbol, and followed by one or more item instance references.
* An optional *outputs* clause, starting with the `->` symbol, and followed by one or more step or item instance references.
* As with everything else, it's terminated by a trailing semicolon.

The *inputs* clause should always be omitted for the `$initialize` function, and same for the _outputs_ clause for the `$finalize` function.

#### Step Declaration

Step collections (along with the pseudo-steps) are always denoted by round brackets, corresponding to the ellipse representation used for step collections in the graphic CnC representation. A function declaration has the following form:

`(` _«collection-name»_ `:` _«tag-id0»_`,` _«tag-id1»_`,` ... `)`

The _«collection-name»_ is a single identifier used to identify the step collection. For the pseudo-steps, the special identifiers `$initialize` and `$finalize` are used. The portion after the colon is a list of identifiers used to specify the shape of the function's tag. These identifiers are used in the _tag functions_ for the item and step instance references in the input and output clauses.

#### Collection Instance References

Item and step instance references have the same form as their declaration, except that they _key_ and _tag_ components comma-separated lists of host-language _expressions_ rather than identifiers. These expressions should be declared in terms of the tag component identifiers of the function for that input/output clause. This allows the CnC-OCR runtime to determine the inputs and outputs of a step (or psuedo-step) based on its unique tag. Here are some examples of function I/O declarations:

    ( addToInside:     row,   col   )
     <- [ cells:       row-1, col-1 ],
        [ cells:       row-1, col   ]
     -> [ cells:       row,   col   ],
        ( addToInside: row+1, col   );

    ( $initialize: () )
     -> [ cells:          0, 0 ],
        ( addToLeftEdge:  1, 0 ),
        ( addToRightEdge: 1, 1 );

    ( $finalize: n, k ) <- [ cells: n, k ]; 

Note that while the input relationships must be specified exactly, the output relationships are not as strict. The translator tool needs exact input relationships in order to create step instances with the correct inputs, but the output relationships are only used to generate skeleton code for the user. It's still good practice to include the output relationships in the graph specification, but if a particular output relationship is too complex to express in the specification, it can be simplified or omitted. This also means that outputs listed might actually be conditional outputs in the function's implementation.

##### Item Instance Binding

Item instance references can optionally be bound to a local name for use in a function's implementation:

`[` _«instance-name»_ `@` _«collection-name»_ `:` _«key-expr0»_`,` _«key-expr1»_`,` ... `]`

For example, in the step I/O declaration for `addToInside` above, the step has two different inputs from the `cells` item collection, and one output from the same collection. By default, the generated function will use the name `cells` for these values, appending integers to the end of the identifiers. In this case, you would end up with two parameters named `cells0` and `cells1`, and an output variable named `cells2`. If we wanted more succinct names instead&mdash;such as `a`, `b` and `c`&mdash;we could change the definition as follows:

    ( addToInside:     row,   col   )
     <- [ a @ cells:   row-1, col-1 ],
        [ b @ cells:   row-1, col   ]
     -> [ c @ cells:   row,   col   ],
        ( addToInside: row+1, col   );

##### Tag Ranges

We provide two built-in functions for specifying _ranged_ key/tag components: `$range` and `$rangeTo`. Both functions take a _start_ and an _end_ argument. The _end_ is exclusive for `$range`, but inclusive for `$rangeTo`. Both functions also have a single-argument variant, where the _start_ value is assumed to be zero. In other words, `$rangeTo(a, b)` is equivalent to `$range(a, b+1)`, and `$range(x)` is equivalent to `$range(0, x)`.

Ranges can be used on input or output instances. Let's say that we have an application that creates 5 item instances, updates them "iteratively" in some processing step, and then reads the results after 10 iterations. Here is an example of how we might specify this application using ranges:

    [ SomeType data: index, iter ];

    ( $initialize: () )
     -> [ data:    $rangeTo(1, 5), 0 ],
        ( process: $rangeTo(1, 5), $rangeTo(1, 10) );

    ( process: index, iter )
     <- [ in  @ data: index, iter-1 ]
     -> [ out @ data: index, iter   ];

    ( $finalize: () ) <- [ data: $rangeTo(1, 5), 10 ];

##### Conditional I/O

Not all applications have completely static input / output relationships. Sometimes it is helpful if we can make an input or output instance conditional. Let's say we have a compute step that depends on a data item at `i`, and at `i-1`. However, the step with tag `i=0` does not have a corresponding `i-1` value. We can make the `i-1` input conditional by using the `$when` built-in with a condition:

    ( compute: i )
      <- [ x @ data: i-1 ] $when(i > 0),
         [ y @ data: i   ];

If `data` has a pointer type, then `x` will be null when the condition is false. Conditions are currently not supported for inputs with raw (non-pointer) types.
