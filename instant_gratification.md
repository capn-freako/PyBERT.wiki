# Installation and Setup

## Conda (Suggested)

**Note:** These instructions changed significantly with the release of version 4.1.0.

**Note: The instructions for _Windows_/_Linux_/_MacOS_(old & new) are all the same.**

In order to get PyBERT up and running on your machine _right now_, follow these steps:

1. If you do not already have _Miniconda_ installed, [install the _Miniconda_ Python Distribution](https://docs.conda.io/en/latest/miniconda.html).

    **Note:** It is _very_ important to select the "install just for me and do not require administrative privileges" option when installing _Miniconda_.

    - Those of you having previously installed _PyBERT_ will notice a change here.
To learn why we've changed these instructions from _Anaconda_ to _Miniconda_, see [this FAQ entry](https://github.com/capn-freako/PyBERT/wiki/pybert_faq#why-miniconda).

1. After that completes, launch an appropriate command prompt shell with the `base` environment activated.

    How you run an "appropriate command prompt shell with the `base` environment activated" depends on both your platform and the options you selected during _Miniconda_ installation.
The installer should have given you instructions on getting into this state, in its last few messages.
The telltale sign that you are correctly configured is seeing: `(base)` somewhere in your command prompt prefix.

1. Install and activate the new _LibMamba_ dependency constraint solver:
    * `conda install conda-libmamba-solver`
    * `conda config --set solver libmamba`

    **Note:** It seems to be critical that you do this _first_, immediately after installing _Miniconda_ and _before_ installing anything else. (We don't know why.)

1. Install `conda` build applications:
    * `conda install conda-build`
    * `conda install conda-verify`

1. Create a custom Anaconda environment:
    * `conda create -n pybert`

1. Activate the environment:
    * `conda activate pybert`

1. Install _PyBERT_ into the environment, and test:

    * `conda install -c dbanas -c conda-forge -c defaults --override-channels --channel-priority python=3.10 pybert=5`
    * `pybert`

__Any trouble with above instructions, please send command prompt full window screen shot to: "David Banas <capn.freako@gmail.com>".__

## PyPi and Pip Support (Not Suggested)

We **strongly encourage** you to follow the instructions above and use `conda` to install _PyBERT_.
`conda` is able to install more performant libraries that are compiled specifically for your operating system while `pip` has to use a more generic option for some dependencies, resulting in poorer performance.
That said, _PyPi_ packages are uploaded and supported.

1. [Create a virtualenv and activate it](https://docs.python.org/3/tutorial/venv.html#creating-virtual-environments). `python -m venv --prompt pybert`

1. Activate the new virtual environment: `source pybert/bin/activate`

1. Install [_PyBERT_](https://pypi.org/project/PipBERT/) into the environment: `pip install PipBERT`

    - **Note the new PyPi package name!**
    (Someone snuck in and stole "PyBERT" while I was asleep at the switch and has been non-responsive to my requests to give it back. :( )

1. Start the application with `pybert`.

## Desktop Shortcut

After installing PyBERT, you should be able to create a desktop shortcut directly to the application.  This will prevent you from opening up a shell and activating conda every time.  Navigate to your python install location.  With conda this was, `C:\Users\David\anaconda3\envs\pybert\Scripts`.   You should see a pybert executable in this folder.  Create a shortcut directly to that executable.  Additionally, you can update the "Start In" field so that the save/open menu and logs are saved in that new folder versus a default system folder.
