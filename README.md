# eed_basic_utils

Basic utility functions used across EED Python projects.

## Installation

Requires Python 3.12 or newer.

```bash
pip install eed-basic-utils
```

Or, with uv:

```bash
uv add eed-basic-utils
```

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
