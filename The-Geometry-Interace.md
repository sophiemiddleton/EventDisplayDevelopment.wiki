## GeomInterface: Purpose

The GeomInterface is a class. The mu2e_geom can be built from the gdml and stored as a GeomInterface object. 
The GeomInterface contains any functions which involve talking to the base GDML. This includes functions to descend the geometry hierarchy to access the solenoids. By default, the module is set to use the InsideDs only. In this instance, only the detector solenoid appears on the event display. There is also the option to draw the CRV.

For the majority of purposes, the Geom Interface will not require editing.

In the future, a choice of what is shown by default will be user-defined via an FCL parameter.

## GeomUtil: Coordinate Transforms

GeomUtil is a Utillity class. Its purpose is to translate between Mu2e <---local-----> GDML systems.
In order to align our RecoDataProducts with the GDML geometry it was necessary to convert from Tracker-->Mu2e-->GDML. This transform is done in the interface and should not require editing.



