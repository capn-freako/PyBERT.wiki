# Developer Installation Instructions

**WARNING:** In progress!

**Note:** These instructions are for _developers_ only!
If you are a user, who does not intend to modify the PyBERT source code, back up and choose _Instant Gratification_, instead.

**Note:** You may also wish to follow these instructions if you want to test the code in an unreleased development branch to, for instance, provide feedback to the developers.

**Note:** I'm assuming you're working at a _Bash_, or _Sh_, prompt. If you're using _Csh_, please, make the necessary translations to the following commands.

## Installing PyBERT in _Development_ mode.

If you wish to install PyBERT in a way that allows you to see immediate feedback to any changes you make to the PyBERT source code, follow these steps:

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

1. Create and activate a custom Anaconda environment for _PyBERT_ development:

    * `conda create -n pybert-dev`
    * `conda activate pybert-dev`

    **Note:** At this point, you should see that `(base)` has been replaced by `(pybert-dev)` in your prompt.

1. Install Python 3.10 into the new environment:

    * `conda install -c conda-forge -c defaults python=3.10`

1. Install _PyBERT_'s dependencies into the new environment:

    * `conda install -c dbanas -c conda-forge -c defaults --only-deps pybert=5`

1. Fork/clone the PyBERT GitHub repository to your machine.

    1. From the [main PyBERT repository](https://github.com/capn-freako/PyBERT), make your own fork of PyBERT by clicking where shown:

        ![GitHub Screen Shot Showing Fork Icon](img/click_fork.png)

    1. From _your new fork_ of PyBERT, clone, or download, to your working machine, by clicking where shown:

        ![GitHub Screen Shot Showing Clone Icon](img/click_clone.png)

        and entering the following command:

        `git clone <PASTE>`

    **Note:** If you don't wish to create your own fork of the _PyBERT_ project, you may just clone mine.
However, note that you won't be able to push any changes you make to the Python source code back up to _GitHub_!

1. Move into the newly created `PyBERT/` directory and install _PyBERT_ in "development" mode:

    `conda develop src/`

1. If you wish to develop on something other than the main branch then check it out:

    `git checkout <branch>`

1. Test your new development mode installation of _PyBERT_, by executing the following command:

    `python -m pybert`

    You should see the usual PyBERT GUI application appear on your screen.

You are now ready to begin changing the PyBERT source code and testing those changes.
Of course, you must quit and restart PyBERT, after making a source code change, in order to see its effects.

## Installing PyAMI in _Development_ mode.

If you also wish to install _PyAMI_ in development mode, enter the following commands from the same command prompt and from within the `PyBERT/` directory:

1. `git submodule update --init PyAMI/`
1. `conda uninstall --force pyibis-ami`
1. `conda develop ./PyAMI/`
1. `python -c "import pyibisami as dut; print(dut.__file__)"`

In response to the last command, you should see something like:

`C:\Users\capnf\Documents\GitHub\PyBERT\PyAMI\pyibisami\__init__.py`
