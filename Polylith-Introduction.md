# Introduction `python-polylith` in `niagads-pylib`

The [`NIAGADS/niagads-pylib`](https://github.com/NIAGADS/niagads-pylib) project leverages the [Polylith architecture](https://polylith.gitbook.io/polylith) through the [python-polylith](https://github.com/polylith-python/python-polylith) toolset to enable scalable, maintainable, and modular Python development.

Polylith encourages a **functional programming approach** to software design—favoring pure, stateless functions, clear separation of side-effects, and composition of small, reusable units. In functional programming, functions should always produce the same output given the same input, regardless of context or environment. By thinking in terms of functions and immutable data, you can build components that are easier to test, understand, and reuse across multiple projects. This approach complements the Polylith architecture's emphasis on modularity and code reuse.

This page provides an introduction to the Polylith concept as applied in this repository, and basic guidance to get you started.

---

## What is Polylith?

Polylith is an architecture pattern designed for building **modular monorepos** with a focus on code reuse and simplicity. It enables you to divide your codebase into composable bricks—**components**, **bases**, and **projects**—that can be assembled into applications and services.

**Key benefits:**
- **Reusability:** Share components across multiple projects and services.
- **Simplicity:** Clear separation of concerns.
- **Scalability:** Add new features or projects without code duplication.
- **Functional style:** Encourages the use of pure functions and functional composition for better testability and maintainability.

---

## Polylith Structure in `niagads-pylib`

The repository structure relevant to python-polylith at the root is as follows:

```
niagads-pylib/
├── bases/           # Polylith "bases": entry points (e.g., CLI, API)
├── components/      # Polylith "components": reusable units of logic
├── projects/        # Polylith "projects": buildable applications/services
├── development/     # Jupyter notebooks, exploratory scripts, prototypes, etc.
├── workspace.toml   # Polylith workspace configuration
├── pyproject.toml   # Poetry & Python packaging configuration
├── poetry.lock      # Poetry lock file
├── docs/
├── test/            # Project tests (may reference Polylith bricks)
├── ...
```

**Key files and directories:**
- [`bases/`](https://github.com/NIAGADS/niagads-pylib/tree/main/bases): Contains the entry points for applications, such as command-line interfaces or APIs.
- [`components/`](https://github.com/NIAGADS/niagads-pylib/tree/main/components): Houses reusable, self-contained units of code ("bricks") that can be shared across multiple projects.
- [`projects/`](https://github.com/NIAGADS/niagads-pylib/tree/main/projects): Contains buildable applications or services, each combining selected bases and components.
- [`development/`](https://github.com/NIAGADS/niagads-pylib/tree/main/development): Jupyter notebooks, scripts, and exploratory or prototype code. This is a good place for analysis, experimentation, and demos.
- [`workspace.toml`](https://github.com/NIAGADS/niagads-pylib/blob/main/workspace.toml): Configuration file for python-polylith, defines the workspace and links bricks to projects.
- [`pyproject.toml`](https://github.com/NIAGADS/niagads-pylib/blob/main/pyproject.toml): Poetry and Python packaging configuration.
- [`test/`](https://github.com/NIAGADS/niagads-pylib/tree/main/test): Contains tests, which may target components, bases, or entire projects.

---

## python-polylith CLI Basics

All Polylith commands should be run using the Poetry plugin, which is invoked with `poetry poly` (or `poetry polylith`, but `poly` is the recommended alias):

### See Workspace Information

```sh
poetry poly info
```

Displays general information about the workspace and its bricks.

### List Third-Party Libraries

```sh
poetry poly libs
```

Shows all third-party libraries referenced by the workspace (not your own bricks/components).

### Create a New Component

```sh
poetry poly create component my_component
```

Creates a new reusable component in the `components/` directory.

### Create a New Base

```sh
poetry poly create base my_base
```

Creates a new base (entry point) in the `bases/` directory.

### Add a Project

```sh
poetry poly create project my_project
```

Creates a new project that will combine selected bases and components.

### Build and Test

- **Build a project:**  
  ```sh
  poetry poly build my_project
  ```

- **Run tests:**  
  ```sh
  poetry run pytest
  ```

---

## Typical Development Workflow

1. **Create or update components and bases** as needed for your features.
2. **Configure or update projects** to use the appropriate bricks.
3. **Use the `development/` directory for Jupyter notebooks, data exploration, prototyping, or experimenting with new ideas.** 
   - Notebooks and scripts here can import and interact with components and bases, providing an interactive sandbox for rapid iteration and documentation.
4. **Test locally** using `pytest` or other tools.
5. **Use `poetry poly info` and `poetry poly libs`** to keep track of project structure and third-party dependencies.
6. **Commit and push** your changes following repository guidelines.

---

## Further Reading

- [Polylith documentation](https://polylith.gitbook.io/polylith)
- [python-polylith (Python implementation)](https://github.com/polylith-python/python-polylith)
- [Polylith workspace structure](https://polylith.gitbook.io/polylith/structure/workspace-structure)
- [Environment Setup](./Environment-Setup.md) (for setting up your development tools)

---

## Questions?

If you have questions about the Polylith architecture or the structure of `niagads-pylib`, please open an issue in the repository.
