---
title: Best Practices for Decent Python Project
description: A checklist of the things you should not skip when turning a Python script into a real library, from project layout to CI and publishing.
categories: ["Software Development"]
tags: ["Python"]
lastmod: 2023-07-15
date: 2023-07-15
featured: false
draft: true
---

## 1. Introduction

Once you've learned Python, you might want to turn a script into something more ambitious: a real library. This post walks through building a Python library from the ground up, along with resources I've found useful for improving project quality.
I'll keep mining these resources as I learn to write better libraries myself.
A good tool makes your project more appealing and saves you a lot of time.
If you have other recommendations, share them in the comments.

## 2. Think over the goal of your project?

The first step is to consider why you want to create a Python library and what you hope to accomplish.
Once you have a clear idea, think about the following topics:

- How to build a library
- How to write a good codebase
- How to maintain a library
- How to test a library
- How to document a library
- How to deploy a library

The resources I will share are closely related to the above topics.

## 3. Git and GitHub

[*GitHub*] is the first tool you'll need. It stores your code and lets you share your project, and your thoughts, with the rest of the world.
[Git] is the free, open source distributed version control system GitHub is built on, and it handles projects ranging from small to very large. It's worth learning to use both to share your project.
Another one to check out is [git-flow], which lays out ideas and techniques for managing your branches during development. It's worth following even on a solo project. _git-flow_ is more than just an idea; it's also a [tool], and it comes with [commands completion].
Writing a good commit message matters too. To learn more, visit the [blog].

## 4. Documentation

The default document system for Python is [**Sphinx**] and [**reStructuredText (RST)**].
_Sphinx_ is a tool that makes it simple to create clean, well-structured documentation.
_RST_ is an easy-to-read plaintext markup syntax and parser system that is what you see is what you get.
I recommend a [great blog](https://realpython.com/documenting-python-code) from [_Real Python_], a cool website with a lot of great tutorials.

I will leave some other useful resources for you to explore:

- [Sphinx and RST syntax guide (0.9.3)]
- [Sphinx and RST syntax guide (0.9.3)]
- [Sphinx and RST syntax guide (0.9.3)]
- [reStructuredText Markup Specification]
- [Sphinx and RST syntax guide (0.9.3)]
- [Sphinx Themes Gallery]

Feel free to explore and learn more about Sphinx and RST. Be patient, you cannot learn in one day. :smile:

In fact, we can also use `markdown` to write documentation.
However, docstrings still accept three kinds of style: _Google_, _Numpy_, _RST_. Check [Myst] to learn more about this topic, if you are interested.

## 5. Type Annotator

Although some may argue that type hint is incompatible with Python's flexibility, it is one of my favorite features.
It allows you to write more readable and maintainable code.
This feature is provided by the [typing] library.
Sometimes you get tired of writing type hint, or you take over someone else's codebase.
You can take a break with [MonkeyType] :smile:.
It can collect runtime types of function arguments and return values and generate stub files or even add draft type annotations directly to your Python code based on the types it collects.
[Stub files] are a type of file that contains type hints for your code as well as split source code and type hint.
Additionally, [pytype- 🦆✔] can infer types for your Python code - without the need for type annotations.
If you want to learn more about these two tools, please visit the related links.
Despite the fact that both tools are Type Annotator, keep in mind that this is not the reason you do not write type hint.
You should always double-check the types that the tools annotate.

## 6. Type Checker

A type checker is a tool that checks the correctness of a type hint.
It is one of the safety nets for preventing errors in your code. There are several types of type checkers:

- [Mypy]
- [Pyre]
- [Pydantic]

_Mypy_ is a static type checker for Python.
If you sprinkle your code with type annotations, it can type check your code and find common bugs.
As it is a static analyzer, or a lint-like tool, the type annotations are just hints for _Mypy_ and don’t interfere when running your program.
You run your program with a standard Python interpreter, and the annotations are treated effectively as comments.
_Pyre_ is another type checker.
I currently use _Mypy_, and you can choose one you like.
_Pydantic_ is data validation and settings management using python type annotations.
It is not a comprehensive type checker, it only focuses on validating data, and settings.

## 7. Linter

A linter is essentially a program that inspects and provides feedback on your code. It can tell you about the problems in your program and how to fix them. You can run it at any time to ensure that your code meets industry standards. There are several types of linters:

- [Pylint]
- [Flake8]

I now use _Flake8_ to lint my code. Interestingly, there is [rank about linter]. But I do not know if it is convinced or not.
If you choose _Flake8_, you can use extensions to empower your linter. [This repo] contains a list of awesome extensions for _Flake8_.

Here is a list of extensions I use:

- [flake8-bandit]
- [flake8-bugbear]
- [flake8-docstrings]
- [flake8-rst-docstrings]
- [flake8-broken-line]
- [flake8-comprehensions]
- [flake8-eradicate]
- [darglint]
- [safety]

<!-- Link -->

## 8. Package

_Python_ provides [a tutorial] on building and publishing a package, but I prefer [poetry]. It builds and publishes packages, manages dependencies, and handles project management in one tool, saving me a lot of time and effort.
More tools and resources are coming in part 2.

## 9. Miscellaneous

This section contains some other useful information about how to build a professional Python package.

### 9.1 How to write a good README

- [Shields.io] can create quality metadata badges for open source projects.
- [PyPI Stats] can show statistics about your package.
- [For the Badge] is another style of badge. You may find it useful.
- [Beautiful insights for your GitHub repositories] can show you some insights about your GitHub repositories in README. It is pretty cool.
- [amazing-github-template]
- [awesome-pinned-gists]
- [awesome-open-source]
- [cookiecutter]
- [readme-so]
- [how-to-write-readme]

### 9.2 Other useful tools

[https://github.com/replicatedhq/dockerfilelint]
[https://github.com/rubik/radon]
[https://github.com/dry-python/returns]

<!-- link -->

[*github*]: https://github.com
[darglint]: https://pypi.org/project/darglint/
[flake8-bandit]: https://pypi.org/project/flake8-bandit/
[flake8-broken-line]: https://pypi.org/project/flake8-broken-line/
[flake8-bugbear]: https://pypi.org/project/flake8-bugbear/
[flake8-comprehensions]: https://pypi.org/project/flake8-comprehensions/
[flake8-docstrings]: https://pypi.org/project/flake8-docstrings/
[flake8-eradicate]: https://pypi.org/project/flake8-eradicate/
[flake8-rst-docstrings]: https://pypi.org/project/flake8-rst-docstrings/
[git]: https://git-scm.com
[git-flow]: https://jeffkreeftmeijer.com/git-flow/
[safety]: https://pypi.org/project/safety/
[commands completion]: https://github.com/bobthecow/git-flow-completion
[blog]: https://medium.com/@hritik.jaiswal/how-to-write-a-good-commit-message-9d2d533b9052
[sphinx]: https://www.sphinx-doc.org/en/master/
[restructuredtext]: https://docutils.sourceforge.io/rst.html
[great blog]: https://realpython.com/documenting-python-code/
[sphinx and rst syntax guide (0.9.3)]: https://thomas-cokelaer.info/tutorials/sphinx/rest_syntax.html
[restructuredtext markup specification]: https://docutils.sourceforge.io/docs/ref/rst/restructuredtext.html
[sphinx themes gallery]: https://sphinx-themes.org/#themes
[myst]: https://myst-parser.readthedocs.io/en/latest/
[typing]: https://docs.python.org/3/library/typing.html
[monkeytype]: https://github.com/instagram/MonkeyType
[stub files]: https://mypy.readthedocs.io/en/stable/stubs.html
[pytype- 🦆✔]: https://google.github.io/pytype/
[mypy]: https://mypy.readthedocs.io/en/stable/
[pyre]: https://pyre-check.org/docs/getting-started/
[pydantic]: https://pydantic-docs.helpmanual.io/
[pylint]: https://www.pylint.org/
[flake8]: https://flake8.readthedocs.io/en/latest/
[rank about linter]: https://www.slant.co/topics/2692/~best-python-code-linters
[this repo]: https://github.com/DmytroLitvinov/awesome-flake8-extensions
[a tutorial]: https://packaging.python.org/en/latest/tutorials/packaging-projects/#creating-the-package-files
[poetry]: https://python-poetry.org/
[shields.io]: https://shields.io
[pypi stats]: https://pypistats.org/search/%20pyboxes
[for the badge]: https://forthebadge.com/
[beautiful insights for your github repositories]: https://repobeats.axiom.co/
[https://github.com/replicatedhq/dockerfilelint]: https://github.com/replicatedhq/dockerfilelint
[https://github.com/rubik/radon]: https://github.com/rubik/radon
[https://github.com/dry-python/returns]: https://github.com/dry-python/returns
