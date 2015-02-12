# Essential Connectome Data

The following describes the format of the three most essential datatypes available for the hackathon.  Other relevant datastructures will be described in more detail in the [DVID API](https://github.com/janelia-flyem/ConnectomeHackathon2015/wiki/DVID) wiki section.  Descriptions of the skeletal representation of neuronal shapes is described in the section [Neuronal Skeletons](https://github.com/janelia-flyem/ConnectomeHackathon2015/wiki/skeletons).  The first type provides the graph as a list of synapses and connecting bodies/neurons (**the terms *body* and *neuron* will mostly be used interchangeably though a body tends to include neuronal fragments that have not been identified**).  The second type provides meta information on the most important neurons.  The third type is a more traditional graph representation of nodes and edges but the edges represent contact area, not synapse count, as in the first data type.  (The first two datatypes are likely to be refactored in the future and the third type is specific to DVID.)

The datatypes are expressed using [JSON](http://www.json.org/).  Datatype 1 and 2 and can be retrieved through this repo (as "synapses.json" and "neuronsinfo.json" respectively).   All datatypes will be available via the DVID api described later and only available at the hackathon.

The first and third datatype provide information on all bodies that intersect the entire segmented dataset (larger than the seven column region that was manually verified and revised).  As such, there are many small body fragments and untraceable orphan processes.  Attendees should concentrate on *important* bodies.  What is important?  The neurons described in datatype 2 should be included.  One might also consider very big bodies (determined by the graph in datatype 3) or bodies with a lot of synapses (determined by the synapse info in datatype 1).

## Synapse Graph (JSON file format):
*(for legacy reasons synapses are referred to as "T-bars")*

As expected for a hackathon on a connectomics, the most important datatype is the one that describes how the neurons are connected to each other.  We provide this information as list of synapses/T-bars giving the pre-synaptic body and post-synaptic partners.  Each synapse can have multiple partners.  Synapse and partners will heretofore be referred to as elements. Each element has a representative X,Y,Z coordinate (right-handed coordinate system) which is inside the correct body.  A body ID is provided for element (a body ID 0 indicates that the synapse is not on a body label).  There is also a confidence field for each element.  When a proofreader is less sure about the annotation, he/she marks it as 0.5.  This field was not used extensively or consistently in our process but may provide some useful information.

Example: *(inlined comments are delimited by '#' and are included for clarity but are not considered legal JSON format)*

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
                "body ID": 501,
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
            }
         }
    ]
    }

In this example, body 501 has two T-bars and six total partners.  One of the synapses/T-bars on body 501 connects to bodies 435 and 315.  Another T-bar connects body 501 to bodies 315, 130, 1023, and 1432.  In the provided synapses.json file, there are over 40,000 T-bars.  Information on particular body ids like 501 can be retrieved from the next two datatypes.

## Neuron Meta Info (JSON file format)

In the reconstruction, there are thousands of body IDs.  Only a few hundred of these body IDs refer to neurons that are large enough to identify by name/type.  (Some of the neuronal fragments are due to incompleteness in neuronal tracing but constitute a small portion of the dataset.)  We provide information on these body IDs such as its specific name, what cell type it is (neuron types have distinct shape believed to correspond to distinct functionality), the completeness of the neuronal reconstruction (is it finished), what region is the neuron located primarily (column 1, 2, etc for columnar neurons, layer 1, layer 2, etc for tangential neurons).  There is also some cell-type information that will be provided redundantly for each neuron instantiation of the cell type, such as whether the cell type, that the neuron belongs to, exists multiple times in a column, once per column, etc.

Example:

    {
    "neurons": {
       "532": { "name": "T4a", "type": "T4", "ROI": "layer10",
                 "complete": false, "columnar" : false, "periodicity": none
              },
       "301": { "name": "Mi1", "type": "Mi1", "ROI": "H",
                "complete": true, "columnar" : true, "periodicity": 1
              },
       "985": { "name": "Tm3a", "type": "Tm3", "ROI": none,
                "complete": true, "columnar" : true, "periodicity": 2
              }
    }
    }

In this example, there are three important neurons.  The key is the body ID.  The first neuron "T4a" is the name of "T4" type of neuron.  This neuron is non-columnar and occurs primarily in layer 10.  In general, the ROI designated is subjective but a useful guide.  The arbors of neurons often touch multiple layers and columns.  One can quantify the location of different parts of the neuron precisely by consulting the reconstructed skeletons (provided in the repo) and ROI datatypes stored in DVID.   The second neuron "Mi1" is of type "Mi1" and is a columnar cell in the home column.  The "Tm3a" neuron is columnar but actually exists in between columns, so it has no specific ROI designation.  It is believed to occur two times, on average, per column.

## Body Overlap Graph (DVID Label Graph) (JSON file format)

This datastructure includes information on the size of a given body and all the bodies that physically touch it.  The contact area between the bodies is recorded as an edge weight.  The contact area is not a good proxy for connection strength in general, but there must be contact area for a connection to exist.  Overlap between bodies and the body's size might be useful in some analyses, perhaps as a filter.  The surface area for a body can be obtained by summing all of its edge weights.

The *labelgraph* can be obtained from DVID (it is not provided in the repo) as explained in the [DVID API](https://github.com/janelia-flyem/ConnectomeHackathon2015/wiki/DVID) section.  DVID contains the *labelgraph* for the entire reconstruction and *labelgraph* subsets restricted to specific ROIs (column a, layer1, etc).  The user can extract the whole graph, a subgraph, or just query a particular body ID.  In all cases, the data is returned with the format described in the next paragraph.

The graph is simply a list of Vertices and Edges.  Each Vertex has weight that is its size in voxels (each voxel is 10nm x 10nm x 10nm).  Each edge points to two vertices and has weight that is the contact area between those two bodies.

Example:

    {
     "Vertices" : [ # unordered array of vertices
         {
              "Id" : 503,
              "Weight" : 2145667
         },
         {
              "Id" : 721,
              "Weight" : 10234
         }
     ],
     "Edges" : [ # unordered array of edges
         {
              "Id1" : 503,
              "Id2" : 721,
              "Weight" : 321
         },
         { # all connecting edges for subgraph of vertices are specified
              "Id1" : 503
              "Id2" : 1342,
              "Weight" : 854
         }
      }

This example shows a subgraph for nodes 503 and 721.  The have contact area of approximately 321 units where each unit is a voxel face (10nm x 10nm).  When retrieving a subgraph all connecting edges to 503 and 721 are shown so there can be vertex ids in the edge list that are not in the vertex list.
