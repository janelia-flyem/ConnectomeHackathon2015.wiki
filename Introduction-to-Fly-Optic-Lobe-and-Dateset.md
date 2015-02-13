# Drosophila (Fruit Fly) Optic Lobe Anatomy and Dataset

## Why Fly?

There are many reasons to choose the fly brain for connectome analyses.  First, the fly gives us the ability to see interesting circuit motifs in small regions.  This is necessary since reconstructing neuropil in EM is laborious, relegating most analyses to small regions (typically under 100 microns x 100 microns x 100 microns).  Second, there are several parallel research efforts that will allow connectomes to be better leveraged in Drosophila.  For instance, genetic tools exist for the fly that allow biologists to knock-out or activate certain neurons with high precision.  This can be invaluable to uncover the functionality of certain circuits.  Furthermore, it is possible to use light microscopy to extract libraries of neuronal shapes ([Fly Light Project](http://www.janelia.org/team-project/fly-light)), which can help connectome analysis.  Also, because EM data does not reveal the type of neurotransmitter (excitatory or inhibitory), other parallel efforts to sequence the RNA of different cell types are needed.  Note that for this hackathon, our connectome only contains neuronal shapes and their connections (via chemical synapses).  It does not contain transmitter and receptor information or location of gap junctions (electrical synapses).

## Anatomy of the Optic Lobe

![](https://raw.githubusercontent.com/janelia-flyem/ConnectomeHackathon2015/master/wikidata/anatomy.png)

This is a picture of a silver-stained slice through the fly brain showing the basic anatomy of the optic lobes.  Just beneath the retina (R), there are four optic lobes -- lamina (L), medulla (M), lobula (Lo), and lobula plate (Lp).  For orientation, anatomists refer to regions as distal or proximal relative to the center of the brain.  The lamina and distal portion of the medulla receive input from photoreceptors in the retina.  Conceptually, one can think of the lamina and medulla as conveying parallel units of information to deeper regions of the brain.  In the deeper (proximal) parts of the medulla and lobula, more complex interactions occur.  For instance, the fly's ability to detect motion is due to interactions between parallel receptor units in the medulla and lobula.  Information from the optic lobes is conveyed to even deeper brain regions (not described here).

## Reconstructing Seven Medulla Columns -- Motivation

![](https://raw.githubusercontent.com/janelia-flyem/ConnectomeHackathon2015/master/wikidata/roi.png)

Our reconstruction is focused on seven *columns* of medulla as shown above.  The medulla forms hexagonal columnar arrays: one center column with 6 neighbors.  Again, one can think of these columns as parallel units in a receptive field.  There are two main goals for analyzing 7 adjacent medulla columns:

* Biologically, adjacent columns when correlated together should uncover the motion detection circuit.  Fly EM explored this circuitry in a previous reconstruction that is described in [Takemura'13](http://www.nature.com/nature/journal/v500/n7461/full/nature12450.html).  Our seven column dense reconstruction is larger and more comprehensive than the one in this paper and should offer new insights to this critically important circuit.  Furthermore, this circuit is the focus of much research including several theoretical models and general physiological studies.  With this rich background, we may be able to produce reasonable hypotheses on the circuit dynamics from structural connectivity, which can then guide further focused experimentation.
 
* Presumably, these adjacent columns will be very stereotyped and similar in number of neurons, synapses, etc.  It provides an opportunity to study stereotypy, understand biological variability, and examine common motifs over similar columns of neuropil.

## Regions of Interest and Medulla Anatomy

(Please consult the above image.)  We define several regions of the seven medulla columns.

For purposes of analysis, we label the seven columns with different indicators.  The center column (surrounded by 6 adjacent columns) is called the home column (H) and is probably the most thoroughly reconstructed.  The other columns are labeled a-f.  Many prominent medulla neurons are columnar which means they primarily run along the Z-axis of the medulla (also called the proximal/distal axis).  There are also several tangential neurons that connect the columns.  These tangentials run perpendicular to the columnar axis.  Seven columns will contain many partial tangential neurons.  Also, some columnar neurons actually reside in between columns.  For both of these reasons, H is typically considered more completely reconstructed than a-f.  (When possible, reconstruction is often extended beyond seven columns to better capture these neurons.)

The medulla contains many neuronal cell types, which can be distinguished by differences in structure/morphology and gene expression.  A single column may contain a single copy or multiple copies of a cell type.  For instance, each medulla column has one Mi1 cell type, but there appears to be two Tm3 neurons per column where each Tm3 is located at a vertex in the hexagonal array.

We also define regions of interest in the Z direction by layer.  Historically, the medulla has been divided into 10 layers (for more details see Fischbach & Dittrich 1989).  Each layer is often defined by specific neurons that arborize in them.  The distinction between layers is not always obvious and the boundary can be fuzzy (as it is between columns).  As one travels from distal to proximal layers, distinguishing columns is more difficult as there is more cross-columnar communication.


## What We Have and Limitations

Our EM dataset includes seven complete columns (roughly at the center of the dataset) along with several other columns or partial columns (at the edge of the dataset).  Each voxel is 10nm x 10nm x 10nm.  We reconstructed seven medulla columns using techniques found in [Plaza et al '14](http://arxiv.org/abs/1409.1801) and [Plaza '14](http://arxiv.org/abs/1409.1199).  Because the exact boundaries of seven columns are fuzzy and because we did some more tracing outside of the region, the total reconstruction is bigger than the seven columns.  Fly EM produced the following which will be available for the hackathon (some data is available publicly on github and is indicated as ***public***):

* Grayscale (8-bit) dataset that is a superset of the segmented data and the seven column reconstruction
* Automatic segmentation for most of the grayscale dataset (64-bit labels where each label is a body ID) -- (**the terms *body* and *neuron* will mostly be used interchangeably, though a body tends to include neuronal fragments that have not been identified**)
* Proofread and refined segmentation for approximately seven medulla columns 
* Manually drawn regions of interest to define different compartments of the neuropil (such as the different columns and the different layers in the medulla)
* Synapse locations and pre-synaptic / post-synaptic label assignments (**public**)
* Cell names and type classification for several bodies (**public**)
* Skeletons for large neuronal shapes in the dataset (**public**)
* Contact area between all bodies in the dataset as a label graph.  This label graph is also available for each specific ROI.