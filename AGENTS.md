# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal Python project with a single module (`hello.py`) and a test file (`test_hello.py`).

### Running the application

```
python3 hello.py
```

### Running tests

```
pytest test_hello.py -v
```

### Notes

- No build step is required.
- The only external dependency is `pytest` (installed via `pip install pytest`).
- Python 3.12+ is available on the VM; no version manager needed.
- Ensure `~/.local/bin` is on PATH for user-installed pip packages.
