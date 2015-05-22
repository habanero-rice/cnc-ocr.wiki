CnC-OCR (C language) API
========================

<tt><i>G</i></tt> stands for the graph name. <tt><i>S</i></tt> stands for a step collection name.
<tt><i>t0</i></tt>, ..., <tt><i>tN</i></tt> stand for step tag component names. <tt><i>I</i></tt> stands for an item collection name. <tt><i>k0</i></tt>, ..., <tt><i>kN</i></tt> stand for item key component names.

## Data structures

### <tt><i>G</i>Ctx</tt>
The CnC graph context data structure. Contains runtime data structure information, as well as any members declared by the applications programmer as part of the `$context` in the CnC graph spec file. Most CnC API functions require a graph context pointer as the last argument.

### <tt><i>G</i>Args</tt>
A struct used for passing arguments from external (environment) code into the CnC graph's initialization function. For many applications, this struct can be left empty. You can safely use a `NULL` pointer in place of a pointer to an empty argument struct.

## Generated skeleton functions

### <tt>int cncMain(int argc, char *argv[])</tt>
Entry point to the CnC-OCR application. The `argc` and `argv` parameters contain the command line parameters passed to the application, just as in a vanilla C `main` function.

### <tt>void <i>G</i>_cncInitialize(<i>G</i>Args *args, <i>G</i>Ctx *ctx)</tt>
### <tt>void <i>G</i>_cncFinalize(cncTag_t <i>t0</i>, ..., cncTag_t <i>tN</i>, <i>G</i>Ctx *ctx)</tt>
### <tt>void <i>G</i>_<i>S</i>(cncTag_t <i>t0</i>, ..., cncTag_t <i>tN</i>, <i>TX x</i>, ..., <i>TZ z</i>, <i>G</i>Ctx *ctx)</tt>

## CnC graph operations

### <tt><i>G</i>Ctx *<i>G</i>_create()</tt>
### <tt>void <i>G</i>_destroy(<i>G</i>Ctx *ctx)</tt>
### <tt>void <i>G</i>_await(<i>G</i>Ctx *ctx)</tt>

## CnC step operations

### <tt>void cncPrescribe_<i>S</i>(cncTag_t <i>t0</i>, ..., cncTag_t <i>tN</i>, <i>G</i>Ctx *ctx)</tt>

## CnC item operations

### <tt><i>T</i> *cncItemCreate_<i>I</i>()</tt>
### <tt><i>T</i> *cncItemCreateVector_<i>I</i>(size_t count)</tt>
### <tt><i>T</i> *cncItemCreateSized_<i>I</i>(size_t bytes)</tt>
This variant is useful for items with flexibly-sized types.
### <tt>void cncItemDestroy(void *item)</tt>

### <tt>void cncPut_<i>I</i>(<i>T</i> *item, cncTag_t <i>k0</i>, ..., cncTag_t <i>kN</i>, <i>G</i>Ctx *ctx)</tt>
Note that there's no corresponding "get" operation. The gets are handled automatically in the generated code.

## Miscellaneous functions and macros

### <tt>CNC_REQUIRE(condition, format_str, format_args...)</tt>
### <tt>CNC_SHUTDOWN_ON_FINISH(graph_context_ptr)</tt>
### <tt>CNC_SHUTDOWN_ON_FINALIZE(graph_context_ptr)</tt>

### <tt>void *cncMalloc(size_t bytes)</tt>
### <tt>void cncFree(void *ptr)</tt>
