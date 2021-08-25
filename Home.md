Brand new architectures for Everymind

Everymind universe will be built on a new, distributed graph architecture. The original everyGraphs consisted of single-file library files. The new everyGraph universe distributes graphs into multiple files, galaxies (different servers), and Universes (collection of galaxies..

Architecture Goals

Distribute graph

Include solid edge types

Include a restful interface

Include Schemas with schema inheritance

    Universe Schema
        specific Universe Schema inherits universe schema
    Galaxy Schema
        specific galaxy - per server distribution of graph. Galaxies are connected through restful API into a universe. In single server (most) scenarios, Galaxy = universe
        Mindset schema
            Mindsets inherit from mindset schema
            Library files
                Node schemas
                    - inherits node schema
                        - inherits node schemas ...
                Label schema
                    label type schema inherits from label schema
                edge schema
                    edge type schema inherits edge schema
                        edge type schemas inherit edge type schemas ...


Universe

    Galaxies
        Mindsets
            cache
                Libraries
                    Labels
                        raw
                        cooked
                    Nodes
                        raw
                        cooked
                    Edges
                        raw cooked


Engine

    controllers
        [Resolver](https://github.com/DavidRossWallace/everymind-universe/wiki/Resolver)
        Cooker
        Flattener
        Initializer
        Updater
