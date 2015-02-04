# Drosophila (Fruit Fly) Optic Lobe Anatomy and Dataset

## Why Fly?

There are many reasons for choosing the fly brain for connectome analyses.  Size: the difficulty of reconstructing large neuropil in EM has relegated most analyses to small regions (typically under 100 microns x 100 microns x 100 microns).  The fly gives us the ability to see interesting circuit motifs in much small regions.  Collaboration with other neuronal research: several genetic markers exist for the fly that allow biologists to knock-out or activate certain neurons, as well as do other things.  For instance, we can leverage a large library of neuronal cell shapes from the [Fly Light Project](http://www.janelia.org/team-project/fly-light).  In addition, it is important to remember that information like the sign of the neuronal transmitter (excitory or inhibitory) is not evident from EM images alone.  This information needs to be collected with the help of other techniques.  Our current reconstruction only contain neuronal shapes and their connections (via chemical synapse).  It does not contain transmitter and receptor information.

## Anatomy of the Optic Lobe

![](https://raw.githubusercontent.com/janelia-flyem/ConnectomeHackathon2015/master/wikidata/anatomy.png)

## Motivating Reconstructing Seven Medulla Columns

![](https://raw.githubusercontent.com/janelia-flyem/ConnectomeHackathon2015/master/wikidata/roi.png)

## What We Have and Limitations

We reconstructed seven medulla columns using techniques found in [1](http://arxiv.org/abs/1409.1801) and [2](http://arxiv.org/abs/1409.1199).  Because the exact boundaries of seven columns are fuzzy and because we did some more tracing outside of the region, there is additional tracing outside of the seven columns.  Fly EM produced the following which will be available for the hackathon (some data is available publicly on github and is indicated parenthesis as public):

* Grayscale (8-bit) dataset that is a superset of the segmented data and the seven column reconstruction
* Automatic segmentation for most of the grayscale dataset (64-bit labels where each label is a body ID)
* Proofreading and refinement of segmentation for approximately seven medulla columns 
* Manually drawn regions of interest to define different compartments of the neuropil (such as the different columns and the different layers in the medulla)
* Synapse locations and pre-synaptic / post-synaptic label assignments (**public**)
* Cell names and type classification for several bodies (**public**)
* Skeletons for large neuronal shapes in the dataset (**public**)
* Contact area between all bodies in the dataset