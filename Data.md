Describes some of the datastructures used in the hack-a-thon.

## Body Connection (graph) JSON File Format:
_(for legacy reasons synapses are referred to as "T-bars")_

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
