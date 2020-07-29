Welcome to the EventDisplayDevelopment wiki!

# Introduction

This repository contains the sub-code for the development of a TEve based event display for the Mu2e Experiment. 

## What is TEve?

EVE is the Event Visualization Environment within ROOT. It was originally devised for the ALICE experiment but is now used extensively in HEP. EVE provides an application framework for the construction of event-display programs and is built on top of ROOT's GUI, GL and GED infrastructure allowing it to easily integrate with the existing Mu2e Framework.

Eve has a number of distinguishing features:

* Base-classes for representation of visual objects that can be presented in list-tree views, object-editors and rendered via OpenGL (TEveElement and sub-classes).
* Application manager class TEveManager for top-level management of elements, GUI components, geometries, and events; 
* Classes for the presentation of full TGeo geometries (TEveGeoNode and TEveGeoTopNode) as well as of simplified geometries via extraction of shape-data (TEveGeoShape).

TEve GUI interface allows the users to view the geometry and tracks in interactively and zoom in on and rotate interesting features. 

The Geometry Manager class can be used to take care of all the modular components, performing several tasks to insure geometry validity and containing the user interface for building and interacting with the geometry. After its creation, the geometry manager class can be accessed with the global gGeoManager.

Generally, we split the display into Viewer, Scene and Event.

## Who is the intended audience? 

Most of the information we show in an event display can be accessed by both online experts and offline analyst.  A good event display should not, however, require the view to be an "expert." It should be the "top layer" of a robust framework. An Event Display serves as a useful tool for both experts to aid run time monitoring and diagnose issues and for analysts and students to visualize physics events. A professional looking and visually appealing event display framework also serves as useful for outreach to both the public and funding agencies.

## Developers

We built this code on top of the Mu2e Offline code, it has multiple collaborators. The TEveEventDisplay package i.e. the TEveEventDisplay directory is entirely written by Sophie Middleton and Aditi Venkatesh.

# Useful References

* TEve : https://root.cern.ch/eve
* Root TEve Examples : https://root.cern.ch/root/html608/group__tutorial__eve.html
* Alice EVE -  a very useful example of a nice TEve based Event Display: https://github.com/alisw/AliRoot/tree/master/EVE/EveBase