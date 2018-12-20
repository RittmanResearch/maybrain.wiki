# Maybrain

Maybrain is a Python package for analysing and visualising brain connectome and related data.

# Table of Contents		
	
* [Dependencies](#dependencies)	
* [Installation](#installation)	
* [Documentation](#documentation)	
* [Contributing](#contributing)
* [Published papers](#published-papers)		
* [License](#license)		


## Dependencies

To run Maybrain you will need a Python 3.5 installtion and several other packages on which parts of the code depend. The following are required for analysis:

* [Numpy](http://www.numpy.org/) 1.13 or higher
* [NetworkX](http://networkx.github.io/) 2.0 or higher

The following is required for plotting functions:
* [Matplotlib](http://matplotlib.org/) 2.1 or higher
* [Nilearn](https://nilearn.github.io/) 0.5

The following provides some extra functionality for input of certain data types:
* [NiBabel](http://nipy.org/nibabel/) 2.1
* [Mayavi](http://docs.enthought.com/mayavi/mayavi/) 4.5.0
* [bctpy](https://github.com/aestrivex/bctpy) 0.5.0

Software versions higher than those given may also work. If you are not familiar with Python, or you don't want to manually install and deal with each package separately, it is recommended that you install a pre-packaged version that will include most of the above, for example [Anaconda](https://www.anaconda.com). Installation for each package can be found on the individual websites, but if you want to use [Anaconda](https://www.anaconda.com) you will find instructions in the next section.


## Installation

### General process
To install, simply run `setup.py` through `pip`:
```bash
$ pip install .
```

### Using Anaconda/Miniconda

You should create a new environment:

```bash
$ conda create --name maybrain3.5 python=3.5
$ source activate maybrain3.5
```

After this, you will be able to install networkx, nibabel, matplotlib and nilearn:

```bash
(maybrain3.5) $ conda install networkx=2
(maybrain3.5) $ conda install -c conda-forge nibabel=2.1
(maybrain3.5) $ conda install matplotlib=2.1
(maybrain3.5) $ conda install -c conda-forge nilearn=0.4
```

Note that nibabel and nilearn are not officially available in Anaconda, so it is necessary another channel/source (`conda-forge`)

After all these steps, and still with `maybrain3.5` activated, you can install maybrain through `pip` using the `setup.py` provided:
```bash
(maybrain3.5) $ pip install .
```

Installation of bctpy is also easy, by just cloning from the official repository:
```bash
(maybrain3.5) $ git clone https://github.com/aestrivex/bctpy.git
(maybrain3.5) $ cd bctpy
(maybrain3.5) $ pip install .
```


Mayavi has compatibility and installation issues. Thus, the maybrain's module which deals with Mayavvi is not imported automatically. In the specific case of Anaconda, if you want to install mayavi you have to downgrade pyqt. However, that will mean that matplotlib 2.1 also needs to be downgraded to 1.5. If you find a better solution than this, please let us know.

```bash
(maybrain3.5) $ conda install -c menpo mayavi=4.5.0
(maybrain3.5) $ conda install pyqt=4
```

# Documentation

Besides this wiki page itself, we have a [directory](https://github.com/RittmanResearch/maybrain/tree/master/docs) with jupyter notebooks for you to try for yourself while learning to use Maybrain.


# Contributing

The authors are happy for developers to extend, customise, improve or simply to [create an issue](https://github.com/rittman/maybrain/issues). We will create an innovative and meaningful hall of fame for anyone contributing a bug-fix and promise to buy you a beer (or acceptable non-alcoholic alternative) when we meet.

## Submitting a Pull Request
1. Fork it.
2. Create a branch (`git checkout -b my_maybrain`)
3. Commit your changes (`git commit -am "Added message type"`)
4. Push to the branch (`git push origin my_maybrain`)
5. Open a [Pull Request](https://github.com/rittman/maybrain/pulls)
6. Enjoy a refreshing beverage and wait


# Published Papers
* [Rittman, T., et al. (2016). **Regional expression of the MAPT gene is associated with loss of hubs in brain networks and cognitive impairment in Parkinson disease and progressive supranuclear palsy**](https://doi.org/10.1016/j.neurobiolaging.2016.09.001)
* [Vértes, Petra E., et al. (2016). **Gene transcription profiles associated with inter-modular hubs and connection distance in human functional magnetic resonance imaging networks**](https://doi.org/10.1098/rstb.2015.0362)


# License

Maybrain is licensed under the Apache License, Version 2.0. See [LICENSE](https://github.com/RittmanResearch/maybrain/blob/master/LICENSE) for the full license text.
