# Goals

## General Goals

* Bring the community together and learn the state-of-the-art in connectome analysis

* Get a better understanding of how connectomes will be used and the types of analyses and infrastructure needed

* Feedback on DVID API improvements (our hope is to better define API and infrastructure for reconstruction and analysis between teams, so that research effort is better focused)

## Specific Problems
*The goal is to get some discussion and preferably code to help address some of the following challenges.  We hope to provide links to (preliminary) open-source solutions over the course of the next several months.*

* Determine interesting and reoccurring connectivity motifs.  E.g, can the columnar neurons be automatically and correctly clustered into the seven columns by analyzing the connectome?.

* Determine outliers in connectivity.  This could be useful both for understanding how a circuit works and for determining whether there are proofreading errors in the reconstruction.  For instance, in our dataset, we observe that some neurons have autapses (they have synapses that connect to themselves).  Algorithms that can detect whether certain neurons have similar outlier features could be useful.

* We are fortunate in this reconstruction in that many of the neuron types have been determined by light data and Golgi studies and we can map our neuron shapes to this pre-existing library.  It should be possible to determine different classes of neurons by their connectivity pattern.  This would be useful in reconstructions where the neuron type is not easily identifiable morphologically or where there is no pre-existing library.  An interesting problem would be whether neuron types like Mi1 could be automatically determined by examining its connectivity alone.

* Visualization.  How to best visualize a connectome?  For instance, showing a graph where node locations are given by the center of mass might be inferior to showing the node plotted where most of its connections are, depending on the application.  There needs to be flexible ways to manipulate visualizations to inspire analysis.

* The structural connectome does not reveal the transmitter of the synapse, i.e., is a synapse inhibitory or excitory.  It might be possible to determine by information flow or other metrics whether signs are mostly likely to be positive or negative.  Could the determination of just a few of these signs (by separately sequencing the RNA of those cell types) help determine the rest of the network?  Perhaps, even crude hypotheses could be used to guide functional hypotheses that could accelerate experimentation.

* Creation of standard libraries for neuronal simulation for certain circuit motifs.  Perhaps these motifs can be automatically identified in other parts of the fly brain (or in other organisms) and then these simulation models can be reused.

