This page describes the style guidelines we'll try to adhere to for `find_differential_primers`.

# Project Style

* I would like us to adhere as closely as possible to `PEP8` Python guidelines (though we can relax the maximum line length). This will maximise readability and help ensure consistency of style over several projects.
* We should pay attention to `pylint`/`flake8` suggestions of code quality, especially regarding the complexity of code (e.g. function length, numbers of arguments). There are Pythonic ways to code that accommodate these suggestions (e.g. `namedtuple`s for related collections of values that can be passed as a single argument), and they are good practice.

# Implementation

* Code quality checks should be implemented in pre-commit `git` hooks. One of these is included in the repository, and should be enabled in each local repository by issuing the following commands from the repository root:

```bash
mkdir -p .git/hooks
cp git_hooks/pre-commit ./git/hooks
```

* We will also use the [`landscape.io`](https://landscape.io) service when it comes back online to have a public, badged statement of code quality.

# Links

* `flake8`: [https://www.pylint.org/](https://www.pylint.org/)
* `pep8`: [https://www.python.org/dev/peps/pep-0008/](https://www.python.org/dev/peps/pep-0008/)
* `pylint`: [https://www.pylint.org/](https://www.pylint.org/)