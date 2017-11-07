# Maybrain

Maybrain is a module written in Python for visualising brain connectivity data. Its purpose is to allow easy visualisation of brain connectome and related data, and perform various analyses.

# Table of Contents		
	
* [Dependencies](#dependencies)	
* [Installation](#installation)	
* [Documentation](#documentation)	
* [Contributing](#contributing)
* [Published papers](#published-papers)		
* [License](#license)		


## Dependencies

To run Maybrain you will need a Python 3.5 installtion and several other packages on which parts of the code depend. The following are required for analysis:

* [Numpy](http://www.numpy.org/) 1.13.1
* [NetworkX](http://networkx.github.io/) 1.11

The following is required for plotting functions:
* [Mayavi](http://docs.enthought.com/mayavi/mayavi/) 4.5.0

The following provides some extra functionality for input of certain data types:
* [NiBabel](http://nipy.org/nibabel/) 2.1.0

Software versions higher than those given may also work. If you are not familiar with Python, or you don't want to manually install and deal with each package separately, it is recommended that you install a pre-packaged version that will include most of the above, for example [Anaconda](https://www.anaconda.com). Installation for each package can be found on the individual websites, but if you want to use [Anaconda](https://www.anaconda.com) you will find instructions in our [documentation page](https://github.com/RittmanResearch/maybrain/wiki).


## Installation

### General process

To install, simply copy the files that are inside the `maybrain` folder into the **site-packages** folder of your Python installation.

If you are not sure where this folder is located, you can open a Python terminal and run the following code to find where Python searches for installed packages:

```python
import sys
print('\n'.join(sys.path))
```

Another possibility is to run our `setup.py` script:
```bash
$ python setup.py install
```
### Using Anaconda/Miniconda

Anaconda doesn't officially support Mayavi with Python 3, i.e. you cannot just use `conda install mayavi`. So you need to create another environment:

```bash
$ conda create --name maybrain3.5 python=3.5
$ source activate maybrain3.5
```

After this, you will be able to install mayavi (you also can install networkx and nibabel then):

```bash
(maybrain3.5) $ conda install -c menpo mayavi=4.5.0
(maybrain3.5) $ conda install networkx=1.11
(maybrain3.5) $ conda install -c conda-forge nibabel=2.1.0
```

Note that mayavi and nibabel are not officially available in Anaconda, so it is necessary another channel/source (`conda-forge` and `menpo`)

Due to some compatibility issues with mayavi, you will need to downgrade pyqt by running the following command:

```bash
(maybrain3.5) $ conda install pyqt=4
```

After all these steps, and still with `maybrain3.5` activated, you can install maybrain:
```bash
(maybrain3.5) $ python setup.py install
```

# Documentation

We have the following pages for learning to use Maybrain:
* [[Simple Usage with the Command Line | Simple-Usage-with-the-Command-Line]]
* [[Troubleshooting | Troubleshooting]]
* [[Tests Coverage | Tests-Coverage]]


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
* [Rittman, T., et al. (2016). **Regional expression of the MAPT gene is associated with loss of hubs in brain networks and cognitive impairment in Parkinson disease and progressive supranuclear palsy**](https://doi.org/10.1016/j.neurobiolaging.2016.09.001)
* [Vértes, Petra E., et al. (2016). **Gene transcription profiles associated with inter-modular hubs and connection distance in human functional magnetic resonance imaging networks**](https://doi.org/10.1098/rstb.2015.0362)


# License

<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.
