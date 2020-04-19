The TEveMu2e objects reside in a directory: ```TEveMu2eEventDisplay/src/TEveMu2e_base_classes```. 
These classes provide an interface between TEve objects and the mu2e products they represent. The advantage of this is that a TEveMu2e object inherits properties of both the TEve object which represents it on screen, as well as the mu2e product it represents in our data.

One useful feature one could therefore envisage is to plot hits with error line which are taken from a ComboHit accessor and then drawn as an ensemble object with the hit. This could be done in the TEveMu2eHit class.

Another benefit comes in the Track interfaces. We have 2 helix type classes: 
* TEveMu2eHelix, this can be used in any of the Mu2e solenoids and propagates particles based on the BField.  
* TEveMu2eCustomHelix, this uses the outcome of the Kalman Fit and plots particles in the detectors only.

The former of these would require only a few Mu2e accessors e.g. BField. The latter must inherit accessors from the KalSeed to calculate position and direction based on the KalFit outcomes.

