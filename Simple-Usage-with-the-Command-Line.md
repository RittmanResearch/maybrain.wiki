# Basic Principles

The purpose of Maybrain is to allow easy visualisation of brain connectome and related data and perform various analyses.

The code is built around two principal classes, **brainObj** and **plotObj**. The first contains all the information about the brain and numerous functions to change, measure and highlight those. At its heart is a _Networkx_ object, brainObj.G, via which all _Networkx_ functions are available. Some have also been incorporated directly into our code for convenience. The **plotObj** class is a wrapper to enable easy plotting using Mayavi2. It can plot several brain objects and subsets of them (highlights) simultaneously and change basic plot properties. Plots are shown in the mayavi GUI for easy access to a whole range of other Mayavi functions.

# Data Input

Several types of data can be input. The basic connectome is made up of two files: a coordinate file and an adjacency matrix. In fact only the second of these is strictly required.

The coordinate file defines the position of each node. It is a text file where each line has four entries: the node index, x, y and z coordinates. e.g.

```
1 0.0 3.1 4.4
2 5.3 7.6 8.4
3 3.2 4.4 3.1
```

The adjacency matrix defines the strength of connection between each pair of nodes. For n nodes it is an n × n text matrix. Nodes in maybrain are labelled 1,2,... and the order of the rows and columns in the adjacency matrix is assumed to correspond to this. Entering an adjacency matrix with the wrong dimensions will lead to certain doom.

# Importing maybrain
The main functions of maybrain are contained in the brainObj module.

```python
from maybrain import brainObjs as mbt
```

# Importing an adjacency matrix
Firstly, create a brain object
```python
a = mbt.brainObj()
```

This creates a brain object, where a graph is stored as `a.G`. 

Then import the adjacency matrix (note that we are using [this file](https://github.com/rittman/imageAnalysis/blob/master/mean_500.txt), thus we need to add information about the delimiter).

```python
a.importAdjFile("mean_500.txt", delimiter=",")
```

This command imports the adjacency matrix to form the nodes of your graph, but does not create any edges (connections). If you wish to create a fully connected graph with all the available values in the adjacency matrix, then run:

```python
a.applyThreshold()
```

For options to threshold the adjacency matrix to create more sparse graphs, see below.

# Thresholding
There are a few ways to apply a threshold, either using an absolute threshold across the whole graph to preserve a specified number of edges or percentage of total possible edges; or to apply a local thresholding that begins with the minimum spanning tree and adds successive n-nearest neighbour graphs. The advantage of local thresholding is that the graph will always be fully connected, which is necessary to collect some graph measures.

## Absolute thresholding
Apply an absolute threshold applied equally to all edges.
```python
a.applyThreshold(totalEdges = 1000) # retain the most strongly connected 1000 edges
a.applyThreshold(edgePC = 5) # retain the 5% most connected edges as a percentage of the total possible number of edges
a.applyThreshold(tVal = 0.3) # retain edges with a weight greater than 0.3
```

## Local thresholding
Apply a local threshold beginning with the minimum spanning tree to ensure a fully connected graph.

```python
a.localThresholding(totalEdges = 1000) # retain the most strongly connected 1000 edges based on a local threshold
a.localThresholding(edgePC = 5) # retain 5% of the total possible number of edges based on a local threshold
```

# Binary graphs
If necessary the graph can be binarised so that weights are removed.

```python
a.binarise()
```

# Importing 3D spatial information
Provide maybrain with a file that has 4 tab-separated columns:

* column 1 is the list of anatomical labels for each node in the same order as the imported adjacency matrix
* columns 2,3,4 are the x,y,z values for the centre of each node respectively

Ideally these values would be in MNI space (this makes it easier to import background images for plotting and for some other functions), but this is not absolutely necessary. You can use [this file](https://github.com/rittman/imageAnalysis/blob/master/parcel_500_xyz.txt)

```python
a.importSpatialInfo("parcel_500_xyz.txt")
```

# Measuring graph metrics
Maybrain is based on the networkx package (more details [here](https://networkx.github.io/)) which provides a wide range of network measures. These can be accessed as part of the brainObjs module, where networkx is imported as nx. For example:

```python
degs = mbt.nx.degree(a.G) # node degree
```

Results can be written to a file using the extra functions module.

```python
from maybrain import extraFns
extras.writeResults(degs, "degree")
```

Alternatively, maybrain can be used with the pythonic version of the [brain connectivity toolbox](https://sites.google.com/site/bctnet/) which can be found [here](https://github.com/aestrivex/bctpy). For this, the graph needs its adjacency matrix to be saved in a specific format:

```python
a.makebctmat()
```

Functions can then be called on the resulting matrix:

```python
import bct
ci = bct.modularity_louvain_und(a.bctmat) # calculate the Louvain modularity
```

To write these results to a file, they must first be assigned to their respective nodes.

```python
ciOut = a.assignbctResult(ci[0]) # in this case the modularity results come in two arrays, of which we need only the first
extras.writeResults(ciOut, "ci")
```

 
