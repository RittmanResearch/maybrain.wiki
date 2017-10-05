# Installing mayavi and nibabel with Anaconda
Anaconda doesn't officially support Mayavi with Python 3, you cannot just use `conda install mayavi`. So you need to create another environment:

```bash
$ conda create --name maybrain3.5 python=3.5
$ source activate maybrain3.5
```

After this, you will be able to install mayavi (you also need to install networkx and nibabel then):

```bash
$ conda install -c menpo mayavi
$ conda install networkx
$ conda install -c conda-forge nibabel
```

Note that mayavi and nibabel is not officially available in Anaconda, so it is necessary another channel/source (`conda-forge` and `menpo`)

Due to some compatibility issues with mayavi, you will need to downgrade pyqt by running the following command:

```bash
$ conda install pyqt=4
```

After all these steps, and still with `maybrain3.5` activated, you can install maybrain:
```bash
$ python setup.py install
```