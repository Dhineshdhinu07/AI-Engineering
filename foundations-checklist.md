# Foundations Checklist

Use this checklist to track your AI engineering foundations. Check off items as you complete them.

## A. Environment and tools

- [x] Install Python 3.12+ and check the version in a terminal
- [x] Use a terminal: `cd`, `ls`, `mkdir`, `pwd`, `cat`, `rm`
- [x] Install VS Code with the Python extension
- [x] Run a `.py` file with `python file.py`
- [x] Use a REPL and a Jupyter notebook
- [ ] Create a virtual environment (`venv`) and know why you need one
- [ ] Install packages with `pip`, then try `uv`
- [ ] Write a `requirements.txt` (or `pyproject.toml`)
- [ ] Read error messages and tracebacks, bottom to top
- [ ] Use `print()` debugging, then the VS Code debugger (breakpoints)

## B. Python basics

- [ ] Variables, naming rules, comments
- [ ] Data types: `int`, `float`, `str`, `bool`, `None`
- [ ] Type conversion (`int("5")`, `str(5)`)
- [ ] Operators: arithmetic, comparison, logical (`and`, `or`, `not`), `in`, `is`
- [ ] Strings: indexing, slicing, methods (`split`, `join`, `strip`, `replace`, `lower`), f-strings, multi-line strings
- [ ] `input()` and formatted `print()`
- [ ] Conditionals: `if / elif / else`
- [ ] Loops: `for`, `while`, `range()`, `break`, `continue`, `enumerate`, `zip`
- [ ] Truthy and falsy values

**Exercise:** Build a number-guessing game or a simple text-menu program.

## C. Data structures

- [ ] Lists: indexing, slicing, `append`, `extend`, `pop`, `sort`, `sorted`, copying lists
- [ ] Tuples and unpacking
- [ ] Dictionaries: keys and values, `.get()`, `.items()`, `.keys()`, `.values()`, nested dictionaries
- [ ] Sets and set operations
- [ ] List, dictionary, and set comprehensions
- [ ] Mutable vs immutable types
- [ ] Shallow vs deep copy (`copy`, `deepcopy`)
- [ ] Sorting with `key=` and `lambda`

**Exercise:** Parse a list of dictionaries (like API responses) and filter, sort, and summarize them.

## D. Functions and modules

- [ ] Defining and calling functions, return
- [ ] Parameters: positional, keyword, default values, `*args`, `**kwargs`
- [ ] Scope (local vs global)
- [ ] Docstrings
- [ ] `lambda`, and `map` / `filter` basics
- [ ] Importing modules and your own files, `if __name__ == "__main__":`
- [ ] Standard library: `os`, `sys`, `pathlib`, `json`, `datetime`, `random`, `math`, `collections`, `re` (regex basics), `time`, `logging`, `argparse`

**Exercise:** Split a small program into 2-3 files with functions.

## E. Files and data formats

- [ ] Read and write text files with `open()` and `with`
- [ ] Paths with `pathlib`
- [ ] JSON: `json.load`, `json.dump`, `json.loads`, `json.dumps`
- [ ] CSV with `csv` (and a quick look at pandas)
- [ ] Reading `.env` files with `python-dotenv`
- [ ] Reading text from PDFs (a library such as `pypdf`)

**Exercise:** Read a JSON file, transform it, and write a new file.

## F. Errors and robustness

- [ ] `try / except / else / finally`
- [ ] Raising exceptions
- [ ] Common exception types (`KeyError`, `ValueError`, `TypeError`, `FileNotFoundError`)
- [ ] Custom exceptions
- [ ] Retrying a failed operation with a loop and backoff (you will use this daily with APIs)
- [ ] Logging instead of `print` in real code
- [ ] Assertions and basic tests with pytest

## G. Object-oriented basics

- [ ] Classes, objects, `__init__`, `self`
- [ ] Attributes and methods
- [ ] `__str__` and `__repr__`
- [ ] Inheritance (basic)
- [ ] `@dataclass`
- [ ] Enums

## H. Modern Python for AI work

- [ ] Type hints (`str`, `list[str]`, `dict[str, int]`, `Optional`, `Union/|`)
- [ ] Pydantic: models, validation, `.model_dump()`, `.model_validate_json()`, nested models
- [ ] Generators and `yield` (streaming responses use this)
- [ ] Iterators and iterables
- [ ] Context managers (`with`)
- [ ] Decorators (basic)
- [ ] async / await, `asyncio.run`, `asyncio.gather` (APIs and agents use this heavily)
- [ ] Threads vs processes vs async, at concept level
- [ ] F-strings with formatting (`{x:.2f}`)
- [ ] Environment variables with `os.environ`

## I. Web and API basics

- [ ] Understand HTTP: request, response, methods (GET/POST), headers, status codes (200, 400, 401, 404, 429, 500)
- [ ] JSON request and response bodies
- [ ] REST concepts: endpoints, query parameters, path parameters
- [ ] Call an API with `requests`, then `httpx` (sync and async)
- [ ] API keys and authentication headers, and why you never commit a key
- [ ] Rate limits and what 429 means
- [ ] Timeouts
- [ ] Streaming responses and Server-Sent Events (concept)
- [ ] FastAPI: a "hello world" app, path and query parameters, a POST endpoint with a Pydantic model, running with `uvicorn`, the auto-generated docs page
- [ ] Test an endpoint with `curl` or Postman/Thunder Client

**Exercise:** Call a public API, then build a small FastAPI service that wraps it.

## J. Git and project habits

- [ ] `git init`, `add`, `commit`, `status`, `log`, `diff`
- [ ] `.gitignore` (ignore `.env`, `venv`, `__pycache__`)
- [ ] Branches and a basic push to GitHub
- [ ] Project folder structure (`src/`, `tests/`, `README.md`)
- [ ] Writing a clear README

## K. AI-specific groundwork (light, 1-2 days)

- [ ] Create an account and API key with one model provider, and set a spending limit
- [ ] Make your first API call from a Python script and print the response
- [ ] Understand the response object: model, tokens used, content
- [ ] Run a local model with Ollama and call it from Python
- [ ] Set up a notes file where you log decisions and results for every project

## L. Setup done = ready for Week 1 when you can

- [ ] Write a Python script from scratch that reads a file, calls an API, handles errors, and saves structured output
- [ ] Explain a traceback without help
- [ ] Create and activate a `venv`, install a package, and commit your code to GitHub

## Learning tip

Since you already work with Claude on code, use it as a tutor here. Write each exercise yourself first, then ask for a review and explanations of what you got wrong. Don't let it write the code, or you won't build the muscle.

A good free base is CS50P (Harvard's Python course), which covers sections A-F well.
