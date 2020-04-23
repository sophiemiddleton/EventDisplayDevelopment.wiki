# The TEveEventDisplay Module

## Mu2e Offline: ART and FCL 

## Running the module

Once you have set up your Mu2e environment you can run the TEve display on a chosen FCL and Art combo via:

``` $ mu2e -c CallerExample/fcl_name.fcl ArtExample/art_name.art --nevts 10```

adjust the  ```--nevts``` as you wish.

## prolog Instances

Withn ```TEveEventDisplay/fcl/prolog.fcl``` there are a number of instances set up. These allow the user to have a set of parameters, ready set for a given purpose e.g. Helix Track in Tracker, Calo Only, Cosmic Only. 

To call each of these instances I added the ```CallerExamples```. They may need updating. Contact me if you have issues. You will also require som art files. I can send instructions as to how to generate these is you are not sure.




