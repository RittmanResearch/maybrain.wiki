# Maybrain

Maybrain is a module written in Python for visualising brain connectivity data. Its purpose is to allow easy visualisation of brain connectome and related data, and perform various analyses.

# Table of Contents		
	
* [Dependencies](#dependencies)	
* [Installation](#installation)	
* [Documentation](#documentation)	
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

# Documentation

We have the following pages for learning to use Maybrain:
* [[Simple Usage with the Command Line | Simple-Usage-with-the-Command-Line]]
* [[Troubleshooting | Troubleshooting]]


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
* [Vértes, Petra E., et al. (2016). Gene transcription profiles associated with inter-modular hubs and connection distance in human functional magnetic resonance imaging networks. Phil. Trans. R. Soc. B, 371(1705), 20150362.](https://doi.org/10.1098/rstb.2015.0362)


# License

<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.
