# Developer Installation Instructions

**WARNING:** In progress!

**Note:** These instructions are for _developers_ only!
If you are a user, who does not intend to modify the PyBERT source code, back up and choose _Instant Gratification_, instead.

**Note:** I'm assuming you're working at a _Bash_, or _Sh_, prompt. If you're using _Csh_, please, make the necessary translations to the following commands.

## Installing PyBERT in _Development_ mode.

If you wish to install PyBERT in a way that allows you to see immediate feedback to any changes you make to the PyBERT source code, follow these steps:

1. If you haven't already, [install the Anaconda Python Distribution](https://www.anaconda.com/download/).  
**Note: Select Python v3.x 64 bit.**

1. Launch the *Anaconda Command Prompt* and create and activate a custom Anaconda environment:
    * `conda create -n pybert-dev`
    * `conda activate pybert-dev`

1. Install _PyBERT_'s dependencies into the new environment:

    * `conda install -c dbanas -c defaults -c conda-forge --only-deps pybert`

1. Fork/clone the PyBERT GitHub repository to your machine.

    1. From the [main PyBERT repository](https://github.com/capn-freako/PyBERT), make your own fork of PyBERT by clicking where shown:

        ![GitHub Screen Shot Showing Fork Icon](img/click_fork.png)

    1. From _your new fork_ of PyBERT, clone, or download, to your working machine, by clicking where shown:

        ![GitHub Screen Shot Showing Clone Icon](img/click_clone.png)

        and entering the following command:

        `git clone <PASTE>`

1. From the same Anaconda command prompt you used, above, to create and activate the _pybert-dev_ environment, move into the newly created _PyBERT_ directory and execute the command:

    `conda develop .`

1. Test your new development mode installation of PyBERT, by executing the following command:

    `python -m pybert`

    You should see the usual PyBERT GUI application appear on your screen.

You are now ready to begin changing the PyBERT source code and testing those changes.
Of course, you must quit and restart PyBERT, after making a source code change, in order to see its effects.

## Installing PyAMI in _Development_ mode.

If you also wish to install _PyAMI_ in development mode, enter the following commands from the same _Anaconda Command Prompt_ from within the _PyBERT_ directory:

1. `git submodule update --init PyAMI/`
1. `conda uninstall --force pyibis-ami`
1. `conda develop ./PyAMI/`
1. `python -c "import pyibisami as dut; print(dut.__file__)"`

In response to the last command, you should see something like:

`C:\Users\capnf\Documents\GitHub\PyBERT\PyAMI\pyibisami\__init__.py`
