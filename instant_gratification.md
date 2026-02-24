# Installation and Setup

**Note:** As of release v6 _PyBERT_ is now Pip-installable; no more Conda!

**Note:** The older Macs w/ Intel silicon are no longer supported.

## 1 - Python Virtual Environment Creation and Activation

**Note:** DO NOT SKIP THIS STEP! It protects your already installed system Python environment from corruption.

### Windows CMD/PowerShell Users Only

1. `%PYTHON% -m venv %HOMEPATH%/.venv/pybert`
1. `%HOMEPATH%\.venv\pybert\Scripts\activate.bat`

### Everyone else, including Windows users running _Git Bash_

1. `python3 -m venv ~/.venv/pybert` (If this fails, try just "python".)
1. `source ~/.venv/pybert/bin/activate` (Windows: `source ~\.venv\pybert\Scripts\activate`)

## 2 - PyBERT Installation and Testing

1. `pip install pipbert`
1. `pybert` (The warning messages may safely be ignored.)

**Please:** If you find any of the above broken then let me know, by sending e-mail to: <capn.freako@gmail.com>, giving me the terminal output and your machine description, so that I can fix things for you. Thanks! :)
