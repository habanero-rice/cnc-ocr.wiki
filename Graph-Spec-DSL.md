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