[![PyPI Badge](https://img.shields.io/pypi/dm/PipBERT)](https://pypi.org/project/PipBERT/)
[![GitHub Badge](https://img.shields.io/github/stars/capn-freako/PyBERT)](https://github.com/capn-freako/PyBERT)
[![GitHub Badge](https://img.shields.io/github/forks/capn-freako/PyBERT)](https://github.com/capn-freako/PyBERT)
[![GitHub Badge](https://img.shields.io/github/license/capn-freako/PyBERT)](https://github.com/capn-freako/PyBERT/blob/master/LICENSE)

Welcome to the PyBERT wiki!

![Head Shot Collage](img/collage.jpg)

**NEW: [v6.1 released](https://github.com/capn-freako/PyBERT/releases/tag/v6.1.4)**  
This release includes:

- _Pip_ installable!

    - _Anaconda_ / _MiniConda_ are no longer required to install and run PyBERT. :)

- A completely re-tooled linear EQ optimizer.

    - The optimizer now does an exhaustive sweep, according to granularities set by the user, just like COM.
    - Optimizer performance has been dramatically improved.

- Expanded Tx de-emphasis (6 taps).

- Expanded Rx DFE (20 taps).

- Direct manual control over frequency domain processing, via: `fmax` and `fstep`.

- User control over S-parameter channel file _windowing_ and _port number correction_.

- Support for Python 3.9, 10, 11, and 12.

- Improved development infrastructure.

    - Now, exclusively `make` driven.
    (Try just `make` for a list of targets.)

**Note:** With this release, we are dropping support for:

- Python 3.8 and earlier.

- Intel-based Macs.

[PyBERT](https://pypi.python.org/pypi/PyBERT) is a serial communication link [bit error rate tester (BERT)](http://en.wikipedia.org/wiki/Bit_error_rate#Bit_error_rate_tester) simulator with a graphical user interface (GUI), written in [Python](https://www.python.org) and making use of the [Enthought Traits/UI](http://code.enthought.com/projects/traits_ui/) packages. It is intended to give students, hobbyists, and curious engineers the ability to play with [serial communication](http://en.wikipedia.org/wiki/Serial_communication) link design concepts. It is _not_ intended as a mission critical tool for use by professional serial communication link designers. There are much better tools available for that purpose.

## Wiki Contents
* [Instant Gratification](instant_gratification)
* [Developer Installation Instructions](dev_install)
* [FAQ](pybert_faq)
* [Source Code](https://github.com/capn-freako/PyBERT)
* [Performance by Platform](performance)
* [Release Notes](release_notes)

