Installation and Setup
======================

CnC-OCR is bundled with the current distribution of OCR. You should clone the entire repository, hosted on the X-Stack project website:

    git clone https://xstack.exascale-tech.com/git/public/xstack.git

The CnC-OCR root directory (which contains the README, LICENSE, etc) should be in the `xstack/hll/` directory. The expected directory structure is as follows:

 * `xstack/` : the root xstack source directory
 * `xstack/ocr/` : the source root for OCR
 * `xstack/hll/` : high-level-libraries for OCR
 * `xstack/hll/cnc/` : CnC-OCR root directory (name doesn't matter)

To set the needed environment variables, navigate to the CnC-OCR root directory and source `setup_env.sh`:

    source setup_env.sh

This script sets the `XSTACK_SRC` variable to point to the xstack repository root, `CNCOCR_INSTALL` to point to the CnC-OCR root, and updates the `PATH` to include the CnC-OCR bin directory (which contains the graph translator tool).