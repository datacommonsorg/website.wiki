# Style Guide

We follow the Google code style guides, and enforce lint tests on commits (which can be fixed with `./run_test.sh -f`)

Please add appropriate levels of testing, including unit-tests or [webdriver](https://github.com/datacommonsorg/website/tree/master/server/webdriver_tests) tests.

## Python / Flask style guide

We follow the [Google Python style guide](https://google.github.io/styleguide/pyguide.html), and automate this with `yapf`

At a high level:

*  Please add documentation for modules and functions

## Typescript / React style guide

We follow the [Google Typescript style guide](https://google.github.io/styleguide/tsguide.html), and automate this with `eslint`

At a high level:

*  Each component should be in a separate file.
*  Please at least add documentation for:
   *  Modules
   *  Components
   *  Exported functions
   *  Interfaces (including comments describing each field)
