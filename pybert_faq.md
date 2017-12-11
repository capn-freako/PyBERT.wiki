# PyBERT FAQ

1. [Why PyBERT?](#why-pybert)
1. [Why Python?](#why-python)
1. [How can I help?](#how-can-i-help)
1. [How do I zoom in on the plots?](#how-to-zoom)
1. [How do I find quick help for configuration values?](#configuration-quick-tips)

## Why PyBERT?
Serial communication links are becoming more ubiquitous in electronic system designs at an astonishing rate. Yet, few tools are available for the analysis of such links, and those that are tend to be fairly expensive, certainly beyond the financial means of the average student/hobbyist. I wanted to release a tool into the public domain, which would bring, at least, the fundamental concepts involved in serial communication link design to anyone wishing to explore them, regardless of financial means or professional access.

## Why Python?
Because I was proficient in it, because the Traits/UI package is a wonderfully convenient tool for wrapping a GUI around a numerical model, and because, in conjunction with the NumPy and SciPy libraries, Python makes an excellent numerical modeling tool, easily qualifying as a MATLAB substitute and, perhaps, even going beyond MATLAB, due to its inclusion of more modern programming concepts and constructs.

## How can I help?
There's plenty to do for the Python coder interested in joining this effort!  
Check the [current issues list](https://github.com/capn-freako/PyBERT/issues) for something that interests you.  
Then, follow these steps to make your first contribution:

1. Fork your own copy of this repository, on GitHub.
1. Clone your new fork, on your working machine.
1. Fix the issue and test your fix.
1. Push your code changes to your GitHub fork.
1. Send me a _Pull Request_.

Thanks for your interest in helping out!

## How to zoom?
Many of the plots allow zooming, in order to give a closer look at a particular region of the plotted data.  
In order to zoom a particular plot:

* Click your mouse pointer somewhere inside the plot you want to zoom.
* Type the 'z' key.
* Click/drag your mouse cursor horizontally, defining your region of interest.

You will notice that some pairs of plots have their horizontal axes updated together. So, for instance, if you zoom in on the master plot, its slave will also zoom into the same region. This was done as a user convenience.

## Configuration quick tips
All configuration value entry fields offer "quick tips" on the meaning of that particular configuration parameter. In order to view this help text, hover your mouse pointer over the user data entry field for the parameter of interest for a few seconds.
