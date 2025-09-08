# Environment Setup for `NIAGADS/pylib-project`

This guide explains how to set up a robust Python development environment for [`NIAGADS/pylib-project`](https://github.com/NIAGADS/niagads-pylib) using **pyenv**, **pipx**, **poetry**, and **python-polylith**. This setup enables isolated Python versions, clean dependency management, and a scalable monorepo architecture using Polylith.

---

## 1. Prerequisites

- **git** (version control)
- **curl** or **wget**
- **build essentials** (e.g., `build-essential`, `libssl-dev`, `zlib1g-dev`, etc. for Linux)
- **Python** (system Python or managed via pyenv, see next step)

---

## 2. Check Your Python Version

Before installing additional Python tools, check if your system Python is version **3.12** or greater:

```sh
python3 --version
```
or  
```sh
python --version
```

- If your Python version is **3.12.x** or higher, you can use your system Python for this project.
- If your Python version is **lower than 3.12**, proceed to the next step to install and manage Python versions with pyenv.

---

## 3. (If Needed) Install pyenv

> **Skip this step if your system Python is version 3.12 or higher.**

**pyenv** lets you easily switch between multiple versions of Python.

### macOS (Homebrew)

```sh
brew update
brew install pyenv
```

### Ubuntu / Linux

```sh
curl https://pyenv.run | bash
```

Add pyenv to your shell (add to `~/.bashrc`, `~/.zshrc`, etc.):

```sh
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init --path)"
eval "$(pyenv virtualenv-init -)"
```

Restart your shell or source the file:

```sh
source ~/.bashrc  # or ~/.zshrc
```

### Verify pyenv

```sh
pyenv --version
```

---

## 4. (If Needed) Install Python with pyenv

> **Skip this step if your system Python is version 3.12 or higher.**

Check the required Python version in [pyproject.toml](../pyproject.toml). For example, to use the latest Python 3.12 release:

```sh
pyenv install 3.12.3
```

_Replace `3.12.3` with the latest patch version of Python 3.12 if a newer one is available._

**Note:**  
If you encounter errors while installing Python with pyenv (such as missing dependencies or build failures), consult the [pyenv Wiki: Common build problems](https://github.com/pyenv/pyenv/wiki/Common-build-problems) for troubleshooting steps and solutions specific to your platform.

---

## 5. Install pipx

**pipx** lets you install and run Python CLI applications in isolated environments.

```sh
python3 -m pip install --user pipx
python3 -m pipx ensurepath
# Restart shell if prompted
pipx --version
```

---

## 6. Install Poetry

**Poetry** is used for dependency management and packaging.

```sh
pipx install poetry
poetry --version
```

If you need a specific version:

```sh
pipx install poetry==1.8.3
```

---

## 7. Install the multiproject and python-polylith poetry plugins

**python-polylith** brings the [Polylith architecture](https://polylith.gitbook.io/polylith) to Python monorepos.

```sh
poetry self add poetry-multiproject-plugin
poetry self add poetry-polylith-plugin
```

---

## 8. Clone the Repository

```sh
git clone https://github.com/NIAGADS/niagads-pylib.git
cd niagads-pylib
```

---

## 9. Set Up the Poetry Environment

- **If you installed Python with pyenv:**  
  Configure the local project directory to use Python 3.12+:

  ```sh
  pyenv local 3.12.3
  ```
  _Replace `3.12.3` with the latest patch version of Python 3.12 if a newer one is available._

- **If you are using your system Python (3.12+):**  
  You do not need to run `pyenv local`.

**Note:** Before installing dependencies, make sure you are on your development branch.  
If you need to create or switch to a development branch:

```sh
git checkout -b my-feature-branch  # or: git checkout my-feature-branch
```

Then install project dependencies:

```sh
poetry install
```

This will create a virtual environment and install all project dependencies.

---

## 10. (Optional) Set the Poetry Virtual Environment as the Python Interpreter in VSCode

To use the Poetry-managed virtual environment with the [VSCode Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python):

1. Open the project folder in VSCode.
2. Open the command palette (`Ctrl+Shift+P` or `Cmd+Shift+P`) and type:  
   ```
   Python: Select Interpreter
   ```
3. Look for an entry similar to:
   ```
   .venv: Poetry Environment (python 3.12.x)
   ```
   or a path like:
   ```
   ~/.cache/pypoetry/virtualenvs/niagads-pylib-xxxx/bin/python
   ```
   and select it.
4. If you do not see the correct environment:
    - Run `poetry env info --path` in your project directory to find the venv path.
    - In VSCode, choose "Enter interpreter path..." and paste the path above, appending `/bin/python` (Linux/macOS) or `\Scripts\python.exe` (Windows).

VSCode will now use the Poetry environment for linting, IntelliSense, testing, and running code.

---

## References

- [pyenv documentation](https://github.com/pyenv/pyenv)
- [pyenv Wiki: Common build problems](https://github.com/pyenv/pyenv/wiki/Common-build-problems)
- [pipx documentation](https://pipx.pypa.io/)
- [Poetry documentation](https://python-poetry.org/docs/)
- [python-polylith](https://github.com/polylith-python/python-polylith)
- [Polylith architecture](https://polylith.gitbook.io/polylith)
- [VSCode Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python)

---

## Troubleshooting

- If `poetry` or `polylith` are not found, ensure `~/.local/bin` is in your `PATH` or restart your shell.
- If you encounter compilation errors during Python install, install the necessary build tools and libraries (see [pyenv Wiki: Common build problems](https://github.com/pyenv/pyenv/wiki/Common-build-problems)).

---

Happy coding!