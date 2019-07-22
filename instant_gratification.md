# Instant Gratification
In order to get PyBERT up and running on your machine, right now, do this:

1. If you haven't already, [install the Anaconda Python Distribution](https://www.anaconda.com/download/).  
**Note: Select Python v3.7 and select 32 vs. 64 bit, to _match your OS_. Do _not_ make your 32/64-bit decision, based on the particular IBIS-AMI models you intend to run in PyBERT. That difference is handled, via the creation of custom Anaconda _environments_, below.**

**Note: I assume, here, that you've installed the 64-bit version of Anaconda, because that is by far the most common scenario. If you're working with a 32-bit OS and have installed the 32-bit version of Anaconda, give the steps, below, a try and contact me, if things don't work right. I'll try to help you get up and running.**

## Linux / MacOS:

**Note: I'm assuming you're working at a _Bash_, or _Sh_, prompt. If you're using _Csh_, please, make the necessary translations to the following commands.**

**Note: If you're installing into MacOS X, skip steps 4 thru 6. MacOS X doesn't currently support 32-bit models.**

1. Create two custom Anaconda environments: one for 32-bit IBIS-AMI models, and one for 64-bit models:
    * conda create -n pybert64
    * CONDA_FORCE_32BIT=1 conda create -n pybert32

1. Activate the 64-bit environment:
    * conda activate pybert64

1. Install _PyBERT_ into the 64-bit environment, and test:

    * conda install -c dbanas -c defaults -c conda-forge pybert
    * pybert

1. Activate the 32-bit environment:
    * export CONDA_FORCE_32BIT=1
    * conda activate pybert32

1. Install _PyBERT_ into the 32-bit environment, and test:

    * conda install -c dbanas -c defaults -c conda-forge pybert
    * pybert

1. Deactivate the 32-bit environment (only when you're done running 32-bit models in PyBERT, obviously):
    * conda deactivate
    * unset CONDA_FORCE_32BIT

## Windows:

**Note: I'm assuming you're working at a Windows command prompt. If you're using one of the "Bash/Sh for Windows" variants, please, use the **Linux / MacOS** instructions, above.**

1. Create two custom Anaconda environments: one for 32-bit IBIS-AMI models, and one for 64-bit models:
    * conda create -n pybert64
    * set CONDA_FORCE_32BIT=1
    * conda create -n pybert32

1. Activate the 64-bit environment:
    * set CONDA_FORCE_32BIT=
    * conda activate pybert64

1. Install _PyBERT_ into the 64-bit environment, and test:

    * conda install -c dbanas -c defaults -c conda-forge pybert
    * pybert

1. Activate the 32-bit environment:
    * set CONDA_FORCE_32BIT=1
    * conda activate pybert32

1. Install _PyBERT_ into the 32-bit environment, and test:
    * conda install -c dbanas -c defaults -c conda-forge pybert
    * pybert

1. Deactivate the 32-bit environment (only when you're done running 32-bit models in PyBERT, obviously):
    * conda deactivate
    * set CONDA_FORCE_32BIT=

__Any trouble with above instructions, please, send Anaconda command prompt full window screen shot to: "David Banas <capn.freako@gmail.com>".__