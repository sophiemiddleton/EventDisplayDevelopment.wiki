## Art

art is an event-processing framework for particle physics experiments. The main reference page for art was published in J.Phys.Conf.Ser. 396 (2012) 022020. It is used by many particle physics experiments.

The art framework consists of a collection of libraries and a few runtime-configurable main programs, all written in C++.

## Events and Runs

At the beginning of a Job i.e. the whole load of events you are looking at Art modules runs a ```BeginJob``` function. This sets up any features required by the bulk. 

At the Run level, the ```Begin Run``` function is called. This sets up anything required on a per run basis.

For our module, we set up our GUI and import the GDML at the BeginJob and BeginRun level respectively.

At the Event level, the ```Analyze``` function is run. This runs functions required on an event by event basis e.g. importing hits or tracks.

## Analyzers

There are 3 types of Art module. For this work, we are concerned only with analyzers. An example is TEveEventDisplay_module.cc . There you will see that the main (event-by-event) function is called Analyze. 

You won't need to know too much about Art for this work just be aware of where you place you functions i.e. at what level.

## Reference

* https://art.fnal.gov/wp-content/uploads/2016/03/art-workbook-v0_91.pdf