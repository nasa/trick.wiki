## Introduction

Trick is NASA's open source simulation framework for running time-based physics models. It builds executable simulations with a common architecture by using user supplied simulation definition files and user supplied "model code". A Trick based simulation automatically provides many capabilities such as real-time synchronization, job scheduling, simulation state saving and restoration (checkpoints), data-recording, interactive variable manipulation (variable server), numeric state integration, and run-time input processing. Trick provides many supporting utilities and libraries, including tools for plotting recorded simulation data.

Trick is written in C/C++, Python, and Java and supports both Linux and MacOSX computer operating systems.

This tutorial covers the basic concepts for developing and operating Trick simulations. It assumes absolutely no previous knowledge of Trick, and should be self-contained, with no need for outside references other than maybe a C book, and/or a UNIX book. By the end of the tutorial you should know how to build a Trick simulation of your own from the ground up. The approach of the tutorial is hands-on.

The intent here is not to teach about simulation math models, nor to teach about C programming, nor UNIX, but rather to teach about the Trick architecture and its capabilities.

The name "Trick" is handed down from motocross. It is not an acronym. It is slang for "really cool"... or something of that nature. :-)

|[Previous](TutorialHome)|[TOC](TutorialHome)|[Next: **Installing Trick**](TutInstallingTrick)|
|---|---|---|