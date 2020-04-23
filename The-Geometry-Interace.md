## Purpose

The GeomInterface contains any functions which involve talking to the base GDML. This includes functions to descend the geometry hierarchy to access the solenoids. By default, the module is set to use the InsideDs only. In this instance, only the detector solenoid appears on the event display.

For the majority of purposes, the Geom Interface will not require editing.

In the future, a choice of what is shown by default will be user-defined via an FCL parameter.

## Coordinate Transforms

In order to align our RecoDataProducts with the GDML geometry it was necessary to convert from Tracker-->Mu2e-->GDML. This transform is done in the interface and should not require editing.



