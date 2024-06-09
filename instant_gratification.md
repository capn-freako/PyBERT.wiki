# Installation and Setup

**Note:** As of release v6 _PyBERT_ is now Pip-installable; no more Conda!

## Quick Installation Steps (Try these first.)

1. `python3 -m venv ~/.venv/pybert6`
1. `source ~/.venv/pybert6/bin/activate` (Windows: `source ~/.venv/pybert6/Scripts/activate`)
1. `pip install PipBERT`
1. `pybert` (The warning messages may safely be ignored.)

## Windows Users Only (And only if the above doesn't work for you.)

1. `%PYTHON% -m venv %HOMEPATH%/.venv/pybert6`
1. `%HOMEPATH%\.venv\pybert6\Scripts\activate.bat`
1. `pip install PipBERT`
1. `pybert` (The warning messages may safely be ignored.)

## Fixing Broken _Chaco_ and/or _Enable_ Builds on Mac M1/M2 Machines Running Python 3.12

If you're running Python 3.12 on a Mac M1/M2 machine and your installation fails trying to build either the _Chaco_ or the _Enable_ package then try these steps:

1. `pip install https://github.com/capn-freako/PyBERT/raw/master/deps/enable-6.1.0.dev0-cp312-cp312-macosx_12_0_arm64.whl`
1. `pip install https://github.com/capn-freako/PyBERT/raw/master/deps/chaco-6.0.0-cp312-cp312-macosx_12_0_arm64.whl`
1. `pip install PipBERT`
1. `pybert` (The warning messages may safely be ignored.)

**Please:** If you find any of the above broken then let me know, by sending e-mail to: <capn.freako@gmail.com>, giving me the terminal output and your machine description, so that I can fix things for you. Thanks! :)
