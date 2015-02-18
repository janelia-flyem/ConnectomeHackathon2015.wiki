# Welcome to the Connectome Hackathon 2015 wiki!

## Overview 
*(see original announcement [here](https://openwiki.janelia.org/wiki/download/attachments/8687459/Connectome+Analysis+Workshop+and+Hackathon.pdf))*

For decades, the challenges behind extracting detailed brain connectivity maps rested in the
acquisition of high-resolution images, followed by the tedious manual tracing of neurons. The advent of high-throughput electron microscopy (EM) imaging, coupled with sophisticated computer vision algorithms, greatly increases our ability to produce large connectivity maps quickly. We have recently seen the successful reconstruction of large connectomes in the mammalian retina and fly optic lobe. Now, exciting challenges are emerging in not just how to process these images, but also how to interpret and analyze the resulting data.

To address these challenges, Janelia Research Campus will host the first workshop and programming hackathon dedicated to connectome data analysis. 

We can divide the questions to address into two general categories. The first is composed of determining how one can derive statistically valid structure from a connectome. Given the often fuzzy connection strength in a connectome derived from the current semi-automated methods, one asks:

* How to find common connectivity motifs within a connectome? 
* What differences between two (or more) connectomes are meaningful and which are irrelevant? 
* How to spot anomalies in the connectome graph? 
* What statistics should be extracted?

The second category is in the use of connectomes for deriving biological insight. This includes questions such as:

* Is it possible to derive possible functional roles for neurons within a connectome, through their connections?
* Given the network structure of a connectome, and a limited set of possible manipulations of the neurons, what are the most informative experiments that can be performed to better constrain the function of the underlying circuits?

The recent work in reconstructing large connectomes has begun to make it possible to discuss these questions not just in theory, but also with specific, concrete data. In this workshop, we hope to address some of these questions. In addition, this workshop should provide, through dialogue and exploration, valuable feedback to the data collectors, allowing them to tighten the loop between the goals of connectomics and the way that data should be collected to best facilitate the answering of these questions. 

The workshop will center around a cutting edge dataset collected from the fly optic lobe by the Janelia Fly EM team, though we welcome participants to bring and/or consider other connectomes. Results and tools will be introduced in the workshop. After preliminary discussions geared to a general audience, the participants will implement open-source algorithms to analyze these datasets. Participants from various backgrounds and disciplines with some programming experience will be attending the hackathon and ideally, these algorithms will include both novel solutions to known problems and/or novel implementations of known algorithms.

A paper that describes some of these issues and some background can be found [here](https://github.com/janelia-flyem/ConnectomeHackathon2015/raw/master/wikidata/tools.pdf)

## Data and Use License

This data cannot be used for biological discovery or biological publications before Fly EM publishes it.  For other purposes (general bio data analysis algorithms, etc), this data is made available under the Open Data Commons Attribution License: http://opendatacommons.org/licenses/by/1.0/. A simple description of the license is provided [here](http://opendatacommons.org/licenses/by/summary/).

## About the Fly EM Team

[Fly EM](http://www.janelia.org/team-project/fly-em) is a project team at [Janelia Research Campus](http://janelia.org/) composed of leading biologists, computer scientists, group leaders, and trained technicians.  Our goal is to both develop the technology to extract connectomes from the fly brain using electron microscopy (EM) images and to analyze these connectomes.  For teams news and other announcements please follow *@janeliaflyem* on Twitter.