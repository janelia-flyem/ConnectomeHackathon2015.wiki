# DVID API and Usage

The distributed, versioned, image-oriented datastore (DVID) ([https://github.com/janelia-flyem/dvid](https://github.com/janelia-flyem/dvid)) is primary infrastructure for serving grayscale and segmentation label volume data.  DVID is not a database but provides a convenient HTTP-based API and business logic to efficiently access the data.  It is meant to provide a unified mechanism to access Big Data, especially to facilitate neuronal reconstruction.

DVID supports many different datatypes, most relevant:

* grayscale8 (8-bit EM grayscale data)
* labels64 (64 bit segmentation labels)
* labelgraph (body overlap graph)
* keyvalue (a simple mapping of names to a files)
* roi (a series of small block ids that define a Region of Interest)

DVID is unnecessary if one is only working with synapse and neuron info files stored statically in this repo.  For this hackathon, one might also access 1) the label graph that contains neuron overlap information and 2) the Regions of Interest (ROIs) that precisely define the boundaries of given neuropil.  Descriptions of how to access this data and other is provided below.

Accessing grayscale8 and labels64 is probably not necessary since a simple dataset explorer tool is available.  For information on accessing the grayscale8 and labels64 datatypes, please consult DVID documentation.

Since DVID has an http interface, many requests can be done on the command line.  For more complicated http requests, please use a relevant http library.  In the following, examples will be provided using the linux command line tool, Curl, and the Python 'requests' package.

Fly EM will host a DVID server for the duration of the hackathon to server the relevant data.  There is a public DVID server that hosts a subset of the grayscale and segmentation data at [http://emdata.janelia.org/](http://emdata.janelia.org/).

## Overview
Admin console for datatypes and DVID health.  Links for documentation on endpoints.  Link for different web tools.

## keyvalue

## labelgraph

## roi