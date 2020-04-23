# The TEveEventDisplay Module

## FCL

Fcl files belonging to a module are found in the fcl directory. Every package in Offline has a ```prolog.fcl``` which defines instances of the modules in the package.

Fcl files can also be used to run the module. The CallerFcls can be used to display various data products.

## Running the module

Once you have set up your Mu2e environment you can run the TEve display on a chosen FCL and Art combo via:

``` $ mu2e -c CallerExample/fcl_name.fcl ArtExample/art_name.art --nevts 10```

adjust the  ```--nevts``` as you wish.

## prolog Instances

Within ```TEveEventDisplay/fcl/prolog.fcl``` there are a number of instances set up. These allow the user to have a set of parameters, ready set for a given purpose e.g. Helix Track in Tracker, Calo Only, Cosmic Only. 

To call each of these instances I added the ```CallerExamples```. They may need updating. Contact me if you have any issues. You will also require some art files. I can send instructions as to how to generate these is you are not sure.




