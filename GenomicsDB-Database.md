## Getting Started

### Required Software

* for Python environment setup, see: the [NIAGADS-pylib documentation](https://github.com/NIAGADS/niagads-pylib?tab=readme-ov-file#developers)
* [VSCode](https://code.visualstudio.com/)

### Required VSCode Plugins

* [Python Extension Pack](https://marketplace.visualstudio.com/items?itemName=donjayamanne.python-extension-pack)
* [autoDocstring](https://marketplace.visualstudio.com/items?itemName=njpwerner.autodocstring) **configure to use Google-style docstrings**
* [Black Formatter](https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter)
* [isort](https://marketplace.visualstudio.com/items?itemName=ms-python.isort)
* [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance)
* [Even Better TOML](https://marketplace.visualstudio.com/items?itemName=tamasfe.even-better-toml)

### Recommended VSCode Plugins

* [indent-rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow)
* [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)
* [Python Indent](https://marketplace.visualstudio.com/items?itemName=KevinRose.vsc-python-indent)
* [Todo Tree](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree)

### Python Learning

#### Helpful Online Tools:

* [Online Python](https://www.online-python.com/)
* [Regular Expression Tester](https://regex101.com/)
* [JSON Editor Online](https://jsoneditoronline.org)

#### Python Typing and Type Hints

* [documentation](https://docs.python.org/3/library/typing.html)
* [Python Type Checking (Guide)](https://realpython.com/python-type-checking/)

#### Pydantic

a Python data validation library, powered by type hints

* [documentation](https://docs.pydantic.dev/latest/)
* [Pydantic Tutorial for Beginners: Enhance Your Data Validation Skills](https://www.youtube.com/watch?v=aMjGAh4cQTU)
* [Pydantic Guide with Practical Examples](https://www.datacamp.com/tutorial/pydantic)

### Navigating the `niagads-pylib`

The NIAGADS Pylib is a `monorepo` containing code for more than just the GenomicsDB Database and ETL Pipeline.  To familiarize yourself with the library, please start your review with the following:

#### Components

* [utils](../../blob/main/components/niagads/utils)
* [database](../../blob/main/components/niagads/database)
* [postgres_dbi](../../blob/main/components/niagads/postgres_dbi)
* [genome](../../blob/main/components/niagads/genome)

#### Bases

* [loaders](../../blob/main/bases/niagads/loaders)
