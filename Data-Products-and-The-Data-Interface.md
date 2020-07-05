## Data Products

Mu2e has a large number of both Reco (reconstruction) and MC (pre-recon) Data Products. These are stored in ```Offline/RecoDataProducts/inc``` and ```Offline/MCDataProducts/inc```. We currently only have infrastructure for the RecoDataProducts but the MC ones should follow the same patterns.

## Building RecoDataProducts

The MDC2018 .art files contain only the raw digis, to see RecoDataProducts you will need to run them through a fcl file (there are some examples in the ExampleFcltoMakeData). This resulting art files should contain the Reco objects. These include things like ```ComboHits``` i.e. tracker hits and ```HelixSeed``` the seed for the helix reconstruction, used to describe tracker tracks. There will also be ```CaloCrystalHits``` and ```CaloClusters```, these are the Calorimeter's Reco objects.

## Collections

A collection is a vector of DataProducts.

## Collection Filler

DataCollection class contains a list of collections associated with an event

In the TEveEventDisplay a list of collections. This is filled in the Analyze function of the module. The Collection Filler class takes care of filling the DataCollections. 

## Adding a New Product

Within the header file of the Collection Filler is an enum that lists the possible RecoDataProducts. To add a product append it to the end of that list and add a corresponding collection to DataCollection and a corresponding filling instruction to the FillRecoCollection function in the CollectionFiller.cc.

## The Data Interface

There are two types of "data" interface. One for Reco products and One for MC products. This stores the functions associated with drawing each data product and should eventually involve templating.