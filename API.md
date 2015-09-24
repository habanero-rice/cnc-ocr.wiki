***:bangbang:
CnC-OCR has been incorporated into the Habanero CnC Framework. Please refer to [habanero-rice/cnc-framework](https://github.com/habanero-rice/cnc-framework) for the latest CnC-OCR source code and documentation.*** 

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

### <tt>void <i>G</i>_<i>S</i>(cncTag_t <i>t0</i>, ..., cncTag_t <i>tN</i>, <i>TX x</i>, ..., <i>TZ z</i>, <i>G</i>Ctx *ctx)</tt>
A CnC step function implementation.
The parameters include the step instance's tag component values, along with all item instances specified as input to the step, which constitute the step inputs.
The step can <i>prescribe</i> new step instances or <i>put</i> new item instances as output.

### <tt>void <i>G</i>_cncInitialize(<i>G</i>Args *args, <i>G</i>Ctx *ctx)</tt>
This is the first function run after the CnC graph is launched.
It corresponds to the <tt>$initialize</tt> pseudo-step in the CnC graph specification.
This function considered a pseudo-step because it is step-like in its outputs, but the input does not come from the item collections.
This function might use file I/O, or just read parameters from the <tt><i>G</i>Ctx</tt> and <tt><i>G</i>Args</tt> structs.

### <tt>void <i>G</i>_cncFinalize(cncTag_t <i>t0</i>, ..., cncTag_t <i>tN</i>, <i>G</i>Ctx *ctx)</tt>
This function corresponds to the <tt>$finalize</tt> pseudo-step in the CnC graph specification.
Its tag is set via the <tt><i>G</i>_await</tt> function.
This function considered a pseudo-step because its input is step-like (item instances), but the output is not.
This function might use file I/O or manipulate non-CnC data structures to produce output.


## CnC graph operations

### <tt><i>G</i>Ctx *<i>G</i>_create()</tt>
Creates a CnC graph context (<tt><i>G</i>Ctx</tt>) struct for use in the CnC computation.
Since the runtime stores much of the information about an executing CnC graph within this structure,
this is usually the first CnC function called within a CnC application.

### <tt>void <i>G</i>_destroy(<i>G</i>Ctx *ctx)</tt>
Frees memory used by the CnC graph's internal data structures (e.g. the item collections).
After this call, the graph context is no longer valid.

### <tt>void <i>G</i>_launch(<i>G</i>Args *args, <i>G</i>Ctx *ctx)</tt>
Launches the CnC graph. This is essentially the "prescribe" action for the initializer pseudo-step.
The <tt>args</tt> parameter may be <tt>NULL</tt> if the initializer function does not require any arguments.

### <tt>void <i>G</i>_await(cncTag_t <i>t0</i>, ..., cncTag_t <i>tN</i>, <i>G</i>Ctx *ctx)</tt>
Sets the tag for the finalizer pseudo-step.
This function is typically called within the <tt><i>G</i>_cncInitialize</tt> function body.
Typically we consider the computation complete when the inputs for the finalizer pseudo-step are available,
which is why the CnC graph execution "awaits" the values computed via the provided tag.


## CnC step operations

### <tt>void cncPrescribe_<i>S</i>(cncTag_t <i>t0</i>, ..., cncTag_t <i>tN</i>, <i>G</i>Ctx *ctx)</tt>
Prescribe an instance of a step from the collection <tt><i>S</i></tt> with the given tag.
Prescriptions should only be made from the <tt><i>G</i>_cncInitialize</tt> function,
or from step functions within the same CnC graph instance.


## CnC item operations

### <tt><i>T</i> *cncItemCreate_<i>I</i>()</tt>
Allocates memory for an instance of an item from collection <tt><i>I</i></tt>.
The size of the item is automatically inferred from the type associated with the
collection <tt><i>I</i></tt> in the CnC graph spec (i.e. <tt>sizeof(<i>T</i>)</tt>).

### <tt><i>T</i> *cncItemCreateVector_<i>I</i>(size_t count)</tt>
Same as <tt><i>T</i> *cncItemCreate_<i>I</i>()</tt>,
except that it allocates enough memory for an item consisting of a vector (i.e., a <tt><i>T</i>[]</tt>),
with the given <tt>count</tt> of elements in the vector.

### <tt><i>T</i> *cncItemCreateSized_<i>I</i>(size_t bytes)</tt>
Allocates a given number of <tt>bytes</tt> of memory for an instance of an item from collection <tt><i>I</i></tt>.
This variant is useful for items with flexibly-sized types.

### <tt>void cncItemDestroy(void *item)</tt>
Frees the memory associated with the given <tt>item</tt> value.
Note that this function does not use the graph context.
Freeing the item value will not free any memory for entries in item collections that are associated with this value.

### <tt>void cncPut_<i>I</i>(<i>T</i> *item, cncTag_t <i>k0</i>, ..., cncTag_t <i>kN</i>, <i>G</i>Ctx *ctx)</tt>
Associates the value given in <tt>item</tt>, with the given key, in the collection <tt><i>I</i></tt>.
The <tt>item</tt> argument must be created by a call to one of the <tt>cncItemCreate<i>*</i>_<i>I</i>()</tt> family of functions.
Note that there's no corresponding "get" operation, since the gets are handled automatically in the generated code.


## Miscellaneous functions and macros

### <tt>CNC_REQUIRE(condition, format_str, format_args...)</tt>
This is just a convenience macro for checking required conditions in the code,
and failing with an error message if the condition isn't met.
The error message uses a <tt>printf</tt>-style format string with variable arguments.
This macro provides no CnC-specific functionality, but is provided for convenience in writing CnC applications.

### <tt>CNC_SHUTDOWN_ON_FINISH(graph_context_ptr)</tt>
Sets a trigger to automatically terminate the application when the graph execution is completely finished
(i.e., all prescribed steps have completed, and the initializer and finalizer pseudo-steps have also completed).

### <tt>CNC_SHUTDOWN_ON_FINALIZE(graph_context_ptr)</tt>
Sets a trigger to automatically terminate the application as soon as the finalizer pseudo-step completes
(i.e., it doesn't wait for any straggling step function computations or even the initializer).
It is usually better to use <tt>CNC_SHUTDOWN_ON_FINISH</tt> when possible.

### <tt>void *cncMalloc(size_t bytes)</tt>
Some implementations of the CnC runtime require the use of special-purpose memory allocators.
This is a wrapper for the special-purpose runtime allocator.
The pointer returned by this function should only be considered valid within of the current step (or pseudo-step).
Using the pointer outside of that scope results in undefined behavior.

### <tt>void cncFree(void *ptr)</tt>
Frees memory allocated by <tt>cncMalloc</tt>.
Should be called from within the same step (or pseudo-step) as the matching <tt>cncMalloc</tt> call,
otherwise the behavior is undefined.
