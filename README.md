# Structures Final Assignment

# Running the tests

Run all commands from the `src` directory. The commands in the next two sections need [uv](https://docs.astral.sh/uv/); see "Without uv" if you don't have it.

## Change Directory

```bash
cd src/
```

## Run one test file (Recommended)

Use the command that matches how the tests are written.

```bash
# Plain script
uv run test_negative_indexing.py

# unittest tests
uv run python -m unittest -v test_negative_indexing

# pytest tests
uv run --with pytest pytest -v test_negative_indexing.py
```

`--with pytest` makes pytest available for that run without adding it to the project.

## Run all tests

```bash
# unittest tests
uv run python -m unittest discover -v

# pytest (also collects unittest tests)
uv run --with pytest pytest -v
```

The directory also has a `run-tests.sh` script:

```bash
sh run-tests.sh
```

## Without uv

You need Python 3. Run these from the `src` directory.

```bash
# Plain script
python3 test_negative_indexing.py

# unittest tests (one file, then all)
python3 -m unittest -v test_negative_indexing
python3 -m unittest discover -v

# Test script
sh run-tests.sh
```

For pytest tests, install pytest in a virtual environment first:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pytest

python -m pytest -v test_negative_indexing.py   # one file
python -m pytest -v                             # all tests
```

Run `deactivate` to leave the virtual environment.