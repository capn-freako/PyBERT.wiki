Welcome to the PyBERT wiki!

**NEW: v2.3.0 released, which fixes the following issues:**

- #32 The "front porch" of the trimmed impulse response is now fixed at 20% of the total response length, after trimming.

- #33 *.s4p files may now be used directly, as an alternative to _PyBERT_'s built-in channel model.

- #34 The optimizer may now be aborted by the user. And the results obtained thus far may be used in the next simulation run.

- #35 The error in the _Pulse Response Zero Forcing_ approximation, for the last simulation run, is now reported in the optimization (i.e. - _EQ Tune_) tab.

[PyBERT](https://pypi.python.org/pypi/PyBERT) is a serial communication link [bit error rate tester (BERT)](http://en.wikipedia.org/wiki/Bit_error_rate#Bit_error_rate_tester) simulator with a graphical user interface (GUI), written in [Python](https://www.python.org) and making use of the [Enthought Traits/UI](http://code.enthought.com/projects/traits_ui/) packages. It is intended to give students, hobbyists, and curious engineers the ability to play with [serial communication](http://en.wikipedia.org/wiki/Serial_communication) link design concepts. It is _not_ intended as a mission critical tool for use by professional serial communication link designers. There are much better tools available for that purpose.

## Wiki Contents
* [Instant Gratification](instant_gratification)
* [FAQ](pybert_faq)
* [Source Code](https://github.com/capn-freako/PyBERT)
* [Screen Shot](screen_shot)

[![Anaconda-Server Badge](https://anaconda.org/dbanas/pybert/badges/version.svg)](https://anaconda.org/dbanas/pybert)
[![Anaconda-Server Badge](https://anaconda.org/dbanas/pybert/badges/license.svg)](https://anaconda.org/dbanas/pybert)
[![Anaconda-Server Badge](https://anaconda.org/dbanas/pybert/badges/downloads.svg)](https://anaconda.org/dbanas/pybert)
[![Anaconda-Server Badge](https://anaconda.org/dbanas/pybert/badges/installer/conda.svg)](https://conda.anaconda.org/dbanas)
