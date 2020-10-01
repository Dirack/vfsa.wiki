# Welcome to the vfsa wiki!

[This program is available in the Madagascar package! Version 3.0](https://github.com/ahay/src/tree/master/user/dirack)

[![Github release](https://img.shields.io/github/v/release/Dirack/vfsa)](https://github.com/Dirack/vfsa/releases/latest) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0) [![Madagascar](https://img.shields.io/badge/Madagascar-v3.0-blue)](https://github.com/ahay/src/tree/master) [![Build Status](https://travis-ci.com/Dirack/vfsa.svg?branch=master)](https://travis-ci.com/Dirack/vfsa)

![schematic representation of a Zero offset CRS surface](https://github.com/Dirack/vfsa/blob/master/images/crs.png)

The image above is a schematic representation of a zero offset Common Reflection Surface (CRS) (in green). This reflection traveltime surface is determined by 3 parameters (RN, RNIP, and BETA) associated with a normal ray (in red) and with a CMP location in the acquisition surface (P0 point, in red also).

The Very Fast Simulated Annealing (VFSA) algorithm optimizes the global search of these CRS parameters. It uses the semblance between a CRS approximation surface and the reflection surface in the seismic data (in blue in the figure above) as a convergence criterion. The main assumption of this algorithm is the CRS parameters, RN, RNIP, and BETA that produce the best fit between these surfaces will be the optimized ones.

Our program _sfvfsacrsnh_ uses VFSA global optimization to obtain the CRS parameters for a given seismic data cube and CMP. This program uses the non-hyperbolic CRS traveltime approximation in the process by fitting this CRS traveltime approximation surface in the data. Our vfsa package also offers _sfnhcrssurf_ a program to build the non-hyperbolic CRS surface for RN, RNIP, and BETA given.

### Releases

- [v1.1.1](https://github.com/Dirack/vfsa/releases/tag/v1.1.1) (Stable release)
  - New usage example, multi layers model.
- [v1.0.0](https://github.com/Dirack/vfsa/releases/tag/v1.0) (Stable release)
  - [Usage examples](https://github.com/Dirack/vfsa/tree/master/usage_examples)

### Contribute with the next version

* [v1.1.2](https://github.com/Dirack/vfsa/tree/develop/1.1.2).

### Dependencies

* The vfsa programs are designed for the Madagascar seismic processing package. In order to use them, you should install the actual
[Madagascar stable version](http://www.ahay.org/wiki/Installation).

* You should also install the vfsa package in your local Madagascar version if it is not already available. So, follow the steps in the [Installation](https://github.com/Dirack/vfsa#installation) section of our README to add the vfsa programs in the current version of your Madagascar package.

* You can also watch this tutorial of ["how to install your programs in your local Madagascar version"]() on Youtube (In Portuguese, with English subtitles).