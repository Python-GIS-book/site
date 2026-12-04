---
jupyter:
  jupytext:
    text_representation:
      extension: .md
      format_name: markdown
      format_version: '1.3'
      jupytext_version: 1.19.5
  kernelspec:
    display_name: Python 3 (ipykernel)
    language: python
    name: python3
---

# Using and maintaining Python environments 

<!-- #region -->
Here we present some useful tips for maintaining and/or updating Python environments. Note that we introduced how to install Python and to create the Python environment for this book in {doc}`Chapter 1.7 </part1/chapter-01/nb/06-installation>`. This online extra introduces the various package managers for Python and how to create and manage the Python packages installed for use on your own computer.



Tips and tricks for working with Python installations and managing the conda environments. 

Here, we introduce a few good practices, terminology and approaches to ensure that installing Python libraries is a smooth experience.

- When installing Python and specific libraries for it, we recommend to create a  

- When updating a library, if you face issues, it's often better to re-create the whole environment from scracth. 

- Use configuration files to document and keep track of your packages installed in the virtual environment.

<!-- #endregion -->

## Python package managers

Before we can discuss ways to install and manage the versions of Python packages you might use, we first need to review the different {}Python package managers commonly used for this purpose. {term}`Package managers <Package manager>` in Python not only provide a way to install and update Python packages (also known as modules or libraries), but also take care of installing {term}`dependencies <Dependency>` and ensuring that all necessary dependencies are compatible with the currently installed version of Python and each other.

| Package manager | Description | Package repository | Pros | Cons |
|:--------------- |:----------- |:------------------ |:---- |:---- |
| pip (+ venv)    | The built-in Python package installer | [PyPI](https://pypi.org) | Built-in, established, large number of packages | Python-only packages (cannot install conda packages), can be slow to resolve dependencies | 
| conda / mamba   | Widely used package manager for Python and non-Python packages | [Anaconda](https://repo.anaconda.com), [conda-forge](https://conda-forge.org/packages) | Can install non-Python packages, can manage versions of Python, broad scientific user base | conda can be slow to resolve package dependencies, mixing conda and pip packages can break environments, Anaconda is a for-profit company | 
| uv              | The super fast Python package manager | [PyPI](https://pypi.org) | Very fast, can create environments, includes {term}`lock file <Lock file>` support | Python-only packages (cannot install conda packages), install designed to be project-based and could be confusing at first | 
| pixi            | The super fast package manager for conda packages | [Anaconda](https://repo.anaconda.com), [conda-forge](https://conda-forge.org/packages) | Very fast, installs both conda and PyPI packages, includes {term}`lock file <Lock file>` support | Install designed to be project-based and could be confusing at first | 

