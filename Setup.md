Installation and Setup
======================

If you have a copy of the xstack repository, the CnC-OCR root directory (which
contains the README, LICENSE, etc) should be in the `xstack/hll/` directory. The expected
directory structure is as follows:

 * `xstack/` : the root xstack source directory
 * `xstack/ocr/` : the source root for OCR
 * `xstack/hll/` : high-level-libraries for OCR
 * `xstack/hll/cnc-ocr/` : CnC-OCR root directory (name doesn't matter)

If you don't have a copy of the xstack repository, you can still mimic this
directory structure to get the expected behavior. To set the needed environment
variables, navigate to the CnC-OCR root directory and source `setup_env.sh`:

    source setup_env.sh

This script sets the `XSTACK_SRC` variable to point to the xstack repository root,
`CNCOCR_INSTALL` to point to the CnC-OCR root, and updates the `PATH` to include
the CnC-OCR bin directory (which contains the graph translator tool).
