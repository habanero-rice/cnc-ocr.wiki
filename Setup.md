***:bangbang:
CnC-OCR has been incorporated into the Habanero CnC Framework. Please refer to [habanero-rice/cnc-framework](https://github.com/habanero-rice/cnc-framework) for the latest CnC-OCR source code and documentation.*** 

Installation and Setup
======================

CnC-OCR is bundled with the current distribution of OCR. You should clone the entire repository, hosted on the X-Stack project website. You should use the `runtime/master` branch for the latest version of the code. Changes are merged into the `master` branch less frequently. The following Git command will clone the latest revision of the `runtime/master` branch from the X-Stack repository:

    git clone https://xstack.exascale-tech.com/git/public/xstack.git --branch runtime/master --depth 1

The CnC-OCR root directory (which contains the README, LICENSE, etc) should be located at `xstack/hll/cnc/`. The expected directory structure is as follows:

 * `xstack/` : the root xstack source directory (`XSTACK_ROOT`)
 * `xstack/ocr/` : the source root for OCR
 * `xstack/hll/` : high-level-libraries for OCR
 * `xstack/hll/cnc/` : CnC-OCR root directory (`CNCOCR_ROOT`)

To set the needed environment variables, navigate to the CnC-OCR root directory and source `setup_env.sh`:

    source setup_env.sh

This script sets the `XSTACK_ROOT` variable to point to the xstack repository root, `CNCOCR_ROOT` to point to the CnC-OCR root, and updates the `PATH` to include the CnC-OCR bin directory (which contains the graph translator and other tools).

You can verify the installation by running the `$CNCOCR_ROOT/test/run_tests.sh` script. The script builds, runs, and verifies the results of a few simple CnC-OCR test programs. More interesting example applications can be found in the `$CNCOCR_ROOT/examples` directory.
