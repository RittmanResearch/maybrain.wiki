# Installing mayavi and nibabel with Anaconda
It seems Anaconda has some sort of problem installing mayavi, you cannot just use `conda install mayavi`. So you need to create another environment:

```bash
$ conda create --name mymayavi python=2
$ source activate mymayavi
```

After this, you will be able to install mayavi (you also need to install networkx and nibabel then):

```bash
$ conda install mayavi
$ conda install networkx
$ conda install -c conda-forge nibabel
```

Note that nibabel is not officially available in Anaconda, so it is necessary another channel/source (conda-forge)

