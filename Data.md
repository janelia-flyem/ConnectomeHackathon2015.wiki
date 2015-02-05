# Essential Data

The following describes the format of the three most essential datatypes available for the hackathon.  Other relevant datastructures will be described in more detail in the [DVID](https://github.com/janelia-flyem/ConnectomeHackathon2015/wiki/DVID) wiki section.  The first type provides the graph as a list of synapses and connecting bodies/neurons.  The second type provides meta information on the most important neurons.  The third type is a more traditional graph representation of nodes and edges but the edges represent contact area, not synapse count, as in the first data type.  (The first two datatypes are likely to be refactored in the future and the third type is specific to DVID.)

The datatypes are expressed using [JSON](http://www.json.org/).  Datatype 1 and 2 and can be retrieved through this repo (as "synapses.json" and "neuronsinfo.json" respectively).   All datatypes will be available via the DVID api described later and only available at the hackathon.

The first and third datatype provide information on all bodies that intersect the entire segmented dataset (larger than the seven columns).  As such, there are many small body fragments and untraceable elements.  Attendees should concentrate on *important* bodies.  What is important?  The neurons described in datatype 2 should be included.  One might also consider very big neurons (determined by the graph in datatype 3) or by neurons with a lot of synapses (determined by the synapse info in datatype 1).

## Body Connection (graph) JSON File Format:
*(for legacy reasons synapses are referred to as "T-bars")*


As expected for a hackathon on a workshop, the most important datatype is the one that describes how the neurons are connected to each other.  We provide this information as list of synapses giving the pre-synaptic body and post-synaptic partners.


The graph is specified as a list of synapses/T-bars.  Each synapse can have multiple partners.  Synapse and partners will heretofore be referred to as elements. Each element has a representative X,Y,Z coordinate (right-handed coordinate system) which is inside the correct body.  A body ID is provided for element.  There is also a confidence field for each element.  When a proofreader is less sure about the annotation, he/she marks it as 0.5.  This field was not used extensively or consistently in our process but may provide some useful information.

Example:

    {
    "data": [ # list of synaspes
         {
            "T-bar": { # i.e pre-synaptic site
                "confidence": 1.0,
                "body ID": 501,
                "location": [241, 452, 143] # x,y,z
            }
            "partners": [ # post-synaptic partners for synapse
                {
                     "confidence" : 0.5, # not very confident
                     "body ID" : 315,
                     "location": [245, 470, 150]
                },
                {
                     "confidence" : 1.0,
                     "body ID" : 435,
                     "location": [225, 420, 180]
                }
            ]
         },
         {
            "T-bar": {
                "confidence": 1.0,
                "body ID": 135,
                "location": [501, 152, 543]
            }
            "partners": [ # sometimes there are >10 partners
                {
                     "confidence" : 1.0,
                     "body ID" : 315,
                     "location": [511, 172, 562]
                },
                {
                     "confidence" : 1.0,
                     "body ID" : 130,
                     "location": [501, 132, 523]
                },
                {
                     "confidence" : 1.0,
                     "body ID" : 1023,
                     "location": [511, 116, 513]
                },
                {
                     "confidence" : 1.0,
                     "body ID" : 1432,
                     "location": [512, 123, 566]
                }
            ]
         }
    ]
    }

## Neuron Meta Info

In the reconstruction, there are thousands of body IDs.  Only a few hundred of these body IDs refer to neurons that are http://www.json.org/large enough to identify by name/type.  (Some of the neuronal fragments are due to incompleteness in neuronal tracing but constitute a small portion of the dataset.)  We provide information on these body IDs such as its specific name, what type of neuron is it (neuron types have distinct shape believed to correspond to distinct functionality), how complete the reconstruction of the neuron was (is it incomplete), what region is the neuron located primarily (column 1, 2, etc).  There are also some cell type information that will be provided for each neuron of the cell type such as whether the cell type that the neuron belongs to exists multiple times in a column, once per column, etc.  (ZZ: stats like volume within an ROI, etc?)

Example:

    {
    "neurons": {
       "532": { "name": "T4a", "type": "T4", "column": none, "layer": 10, "completeness": "partial", "columnar" : false, "periodicity": none},
        ....
    }
    }
