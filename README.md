# l4-practice

Practice repo for a PR-based workflow with CI, branch protection and AGENTS.md.

## Functions

All functions live in `l4tools.py`.

### `word_count(text: str) -> int`

Number of whitespace-separated words in `text`.

```python
>>> word_count("the quick  brown fox")
4
```

### `char_count(text: str, ignore_whitespace: bool = False) -> int`

Number of characters in `text`, optionally excluding whitespace.

```python
>>> char_count("a b c")
5
>>> char_count("a b c", ignore_whitespace=True)
3
```

### `line_count(text: str) -> int`

Number of lines in `text`, as split by `str.splitlines()`.

```python
>>> line_count("one\ntwo\nthree")
3
```

### `truncate(text: str, max_len: int, suffix: str = "…") -> str`

Shorten `text` to at most `max_len` characters, ending with `suffix` if cut.
Raises `ValueError` if `max_len` is less than `len(suffix)`.

```python
>>> truncate("hello world", 8)
'hello w…'
```

## Running tests

```sh
uv run --with pytest pytest -q
```
