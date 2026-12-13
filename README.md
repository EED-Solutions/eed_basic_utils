# eed_basic_utils

Basic utility functions used across EED Python projects.

## Utilities

- `eed_basic_utils.os.file_exists`: Check whether a path points to a file.
- `eed_basic_utils.os.get_git_root`: Find the Git root containing a path.
- `eed_basic_utils.time.sleep_random`: Sleep for a random duration.

## Usage

```python
from eed_basic_utils.os import file_exists, get_git_root
from eed_basic_utils.time import sleep_random

sleep_random(1, 5)
```

## Maintaining this repository

This project is managed with the
[EED Python package Copier template](https://github.com/EED-Solutions/eed_package_template).
After reviewing a new template release, update this repository with
`uvx copier update --trust --vcs-ref <template-tag>`. Preserve the utility
implementation and tests when reviewing generated changes. The lockfile is
owned by this project; run `uv lock` after changing project or dependency
metadata.

The JSON files under `.github/rulesets/` must be imported in the repository's
GitHub settings; adding the files alone does not activate the rules. Publishing
is triggered by a published GitHub Release whose tag matches the version in
`pyproject.toml`. Ensure the PyPI and TestPyPI Trusted Publishers are configured
for `publish.yml` with environments `pypi` and `testpypi`, respectively.
Prereleases publish to TestPyPI; stable releases publish to PyPI.
