# Installation and Setup

**Note: The instructions for _Windows_/_Linux_/_MacOS_ are all the same.**

In order to get PyBERT up and running on your machine:

1. If you do not already have anaconda installed, [install the Anaconda Python Distribution](https://www.anaconda.com/download/).  
1. After that completes, launch the _Anaconda Command Prompt_ application.  See [Anaconda's Getting Started](https://docs.anaconda.com/anaconda/user-guide/getting-started/#cli-hello) for more detail.  **Note: Do NOT use the Windows command prompt!**

1. Create a custom Anaconda environment:
    * `conda create -n pybert`

1. Activate the environment:
    * `conda activate pybert`

1. Install _PyBERT_ into the environment, and test:

    * `conda install -c dbanas -c defaults -c conda-forge pybert`
    * `pybert`

__Any trouble with above instructions, please send Anaconda command prompt full window screen shot to: "David Banas <capn.freako@gmail.com>".__

## PyPi and Pip Support (Not Suggested)

It is **highly encouraged** that you follow the instructions above and use conda to install the application.  Conda is able to install more performant libraries that are compiled specifically for your operating system while pypi has to use a more generic option for some dependencies.  That said pypi packages are uploaded and supported.

1. [Create a virtualenv and activate it](https://docs.python.org/3/tutorial/venv.html#creating-virtual-environments). `python -m venv --prompt pybert`

1. Activate the new virtual environment: `source pybert/bin/activate`

1. Install [_PyBERT_](https://pypi.org/project/PipBERT/) into the environment: `pip install PipBERT`

    - **Note the new PyPi package name!**
    (Someone snuck in and stole "PyBERT" while I was asleep at the switch and has been non-responsive to my requests to give it back. :( )

1. Start the application with `pybert`.
