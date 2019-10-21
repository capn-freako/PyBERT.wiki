# Developer Installation Instructions

**WARNING:** In progress!

**Note:** These instructions are for _developers_ only!
If you are a user, who does not intend to modify the PyBERT source code, back up and choose _Instant Gratification_, instead.

If you wish to install PyBERT in a way that allows you see immediate feedback to any changes you make to the PyBERT source code, follow these steps:

1. If you haven't already, [install the Anaconda Python Distribution](https://www.anaconda.com/download/).  
**Note: Select Python v3.7 64 bit.**

## Linux / MacOS:

**Note: I'm assuming you're working at a _Bash_, or _Sh_, prompt. If you're using _Csh_, please, make the necessary translations to the following commands.**

1. Create and activate a custom Anaconda environment:
    * conda create -n pybert-dev
    * conda activate pybert-dev

1. Install _PyBERT_'s dependencies into the new environment:

    * conda install -c dbanas -c defaults -c conda-forge --only-deps pybert

1. Fork/clone the PyBERT GitHub repository to your machine.

