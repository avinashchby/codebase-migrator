# Python 2 to 3 Migration Reference

## Why Migrate

Python 2 reached end-of-life on January 1, 2020. It receives no security patches. Most libraries have dropped Python 2 support. Staying on Python 2 is a security and maintainability liability.

## Assessment

Before starting, determine scope:

```bash
# Count Python files
find . -name "*.py" | wc -l

# Check for Python 2-specific syntax
grep -rn "print " src/ --include="*.py" | head -20   # print statement (not function)
grep -rn "except.*," src/ --include="*.py" | head -20  # except Exception, e (old syntax)
grep -rn "has_key" src/ --include="*.py" | head -20    # dict.has_key() (removed in 3)
```

## Automated Tool: 2to3

Python ships with `2to3`, a source-to-source translator:

```bash
# Preview changes (dry run)
2to3 -n -W src/

# Apply changes
2to3 -w src/

# Apply specific fixers only
2to3 -w -f print -f except src/
```

### What 2to3 Handles

| Python 2 | Python 3 | Fixer |
|----------|----------|-------|
| `print "hello"` | `print("hello")` | `print` |
| `except Exception, e:` | `except Exception as e:` | `except` |
| `dict.has_key(k)` | `k in dict` | `has_key` |
| `dict.iteritems()` | `dict.items()` | `dict` |
| `xrange(10)` | `range(10)` | `xrange` |
| `raw_input()` | `input()` | `input` |
| `unicode("text")` | `"text"` | `unicode` |
| `long(10)` | `int(10)` | `long` |
| `raise Exception, "msg"` | `raise Exception("msg")` | `raise` |
| `from itertools import izip` | `zip` (builtin) | `zip` |
| `exec code` | `exec(code)` | `exec` |
| `apply(fn, args)` | `fn(*args)` | `apply` |
| `reduce(fn, seq)` | `from functools import reduce; reduce(fn, seq)` | `reduce` |

### What 2to3 Does NOT Handle

- **String/bytes semantics:** In Python 2, `str` is bytes and `unicode` is text. In Python 3, `str` is text and `bytes` is bytes. `2to3` converts `unicode` to `str` but does not fix code that treats `str` as bytes.
- **Integer division:** `5 / 2` returns `2` in Python 2, `2.5` in Python 3. `2to3` does not change this because it cannot determine intent.
- **Dictionary ordering:** Python 3.7+ dicts maintain insertion order. Code that relied on `collections.OrderedDict` for ordering still works but may be unnecessary.
- **Library API changes:** Libraries that changed APIs between their Python 2 and Python 3 versions (e.g., `configparser` vs `ConfigParser`, `urllib` reorganization).

## Manual Attention Required

### String/Bytes

This is the hardest part of the migration. Audit every place the code handles raw bytes (network I/O, file I/O in binary mode, encoding/decoding):

```python
# Python 2 — ambiguous
data = open("file.bin").read()  # str (bytes)
text = data.decode("utf-8")     # unicode

# Python 3 — explicit
data = open("file.bin", "rb").read()  # bytes
text = data.decode("utf-8")            # str
```

Search for:
- `open()` calls without explicit mode — add `"r"` or `"rb"` as appropriate.
- `.encode()` / `.decode()` calls — verify they still make sense.
- `isinstance(x, str)` checks — in Python 2 this checks bytes, in Python 3 it checks text.

### Integer Division

Add `from __future__ import division` to Python 2 files before migration to get Python 3 division behavior. This surfaces division bugs before the migration.

```python
# Add to every file (can be done in bulk):
from __future__ import division

# Then audit: replace / with // where integer division was intended
count = total // page_size  # explicit integer division
```

### urllib Reorganization

```python
# Python 2
import urllib2
response = urllib2.urlopen(url)
encoded = urllib.urlencode(params)

# Python 3
import urllib.request
import urllib.parse
response = urllib.request.urlopen(url)
encoded = urllib.parse.urlencode(params)
```

Recommendation: replace `urllib` with `requests` (or `httpx` for async) during migration. It simplifies the code and avoids the reorganization entirely.

## Testing During Migration

1. **Use `python -W all` to surface deprecation warnings before converting.**
2. **Run tests with both Python 2 and Python 3 during the transition** using tox:
   ```ini
   [tox]
   envlist = py27, py311
   ```
3. **Use `six` as a compatibility layer** if the codebase must support both Python 2 and 3 simultaneously during migration:
   ```python
   import six
   if six.PY3:
       string_types = str
   else:
       string_types = basestring
   ```
   Remove `six` after Python 2 support is fully dropped.

## Post-Migration

1. Remove all `from __future__ import` statements (they are no-ops in Python 3 but add noise).
2. Remove `six` dependency and all `six.` references.
3. Remove Python 2 classifiers from `setup.py` or `pyproject.toml`.
4. Update CI to test only Python 3.8+ (or whatever minimum version you target).
5. Update `Dockerfile` base images to Python 3.x.
6. Run `ruff check --select=UP` to find additional modernization opportunities (f-strings, type hints, etc.).

## Common Gotchas

- **`dict.keys()`, `dict.values()`, `dict.items()` return views in Python 3, not lists.** Code that does `keys = dict.keys(); keys.sort()` breaks. Use `sorted(dict.keys())` instead.
- **`map()`, `filter()`, `zip()` return iterators in Python 3.** Code that indexes into results (`map(fn, items)[0]`) breaks. Wrap in `list()` if a list is needed.
- **Relative imports require explicit syntax.** `import sibling_module` in a package works in Python 2 but fails in Python 3. Use `from . import sibling_module`.
- **`__init__.py` is optional in Python 3 (namespace packages).** But omitting it can cause import confusion. Keep `__init__.py` files.
- **Metaclass syntax changed.** `class Foo(object): __metaclass__ = Meta` becomes `class Foo(metaclass=Meta)`.
