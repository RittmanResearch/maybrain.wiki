# Maybrain

Maybrain is a module written in Python for visualising brain connectivity data. Its purpose is to allow easy visualisation of brain connectome and related data, and perform various analyses.

# Table of Contents		
	
* [Dependencies](#dependencies)	
* [Installation](#installation)	
* [Usage](#usage)	
* [Contributing](#contributing)
* [Published papers](#published-papers)		
* [License](#license)		

# Dependencies

To run Maybrain you will need a Python 2.7 installtion and several other packages on which parts of the code depend. The following are required for analysis:

* [Numpy](http://www.numpy.org/) 1.8.1
* [NetworkX](http://networkx.github.io/) 1.8.1

The following is required for plotting functions:
* [Mayavi](http://docs.enthought.com/mayavi/mayavi/) 4.4.2

The following provides some extra functionality for input of certain data types:
* [NiBabel](http://nipy.org/nibabel/) 1.3.0
* [Infomap multilevel clustering analysis](https://github.com/mapequation/infomap) 

Software versions higher than those given may also work. If you are not familiar with Python, or you don't want to manually install and deal with each package separately, it is recommended that you install a pre-packaged version that will include most of the above, for example [Anaconda](https://www.anaconda.com) or [Enthought Canopy](https://www.enthought.com/downloads/). Installation for each package can be found on the individual websites.

We currently have no idea how it will behave with Python 3.x, but will have to make the switch at some point.


# Installation

To install, simply copy the files that are inside the `maybrain` folder into the **site-packages** folder of your Python installation.

If you are not sure where this folder is located, you can open a Python terminal and run the following code to find where Python searches for installed packages:

```python
import sys
print '\n'.join(sys.path)
```

# Usage

## Basic Principles

The purpose of Maybrain is to allow easy visualisation of brain connectome and related data and perform various analyses.

The code is built around two principal classes, **brainObj** and **plotObj**. The first contains all the information about the brain and numerous functions to change, measure and highlight those. At its heart is a _Networkx_ object, brainObj.G, via which all _Networkx_ functions are available. Some have also been incorporated directly into our code for convenience. The **plotObj** class is a wrapper to enable easy plotting using Mayavi2. It can plot several brain objects and subsets of them (highlights) simultaneously and change basic plot properties. Plots are shown in the mayavi GUI for easy access to a whole range of other Mayavi functions.

## Data Input

Several types of data can be input. The basic connectome is made up of two files: a coordinate file and an adjacency matrix. In fact only the second of these is strictly required.

The coordinate file defines the position of each node. It is a text file where each line has four entries: the node index, x, y and z coordinates. e.g.

```
1 0.0 3.1 4.4
2 5.3 7.6 8.4
3 3.2 4.4 3.1
```

The adjacency matrix defines the strength of connection between each pair of nodes. For n nodes it is an n × n text matrix. Nodes in maybrain are labelled 1,2,... and the order of the rows and columns in the adjacency matrix is assumed to correspond to this. Entering an adjacency matrix with the wrong dimensions will lead to certain doom.

# Contributing

The authors are happy for developers to extend, customise, improve or simply to [create an issue](https://github.com/rittman/maybrain/issues). We will create an innovative and meaningful hall of fame for anyone contributing a bug-fix and promise to buy you a beer (or acceptable non-alcoholic alternative) when we meet.

## Submitting a Pull Request
1. Fork it.
2. Create a branch (`git checkout -b my_maybrain`)
3. Commit your changes (`git commit -am "Added message type"`)
4. Push to the branch (`git push origin my_maybrain`)
5. Open a [Pull Request](https://github.com/rittman/maybrain/pulls)
6. Enjoy a refreshing beverage and wait


# Published papers
* [Rittman, T., et al. (2016). Regional expression of the MAPT gene is associated with loss of hubs in brain networks and cognitive impairment in Parkinson disease and progressive supranuclear palsy. Neurobiology of Aging, 48, 153–160](https://doi.org/10.1016/j.neurobiolaging.2016.09.001)

# License

<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.
