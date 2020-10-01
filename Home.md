# Welcome to the vfsa wiki!

[This program is available in Madagascar package! Version 3.0](https://github.com/ahay/src/tree/master/user/dirack)

[![Github release](https://img.shields.io/github/v/release/Dirack/vfsa)](https://github.com/Dirack/vfsa/releases/latest) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0) [![Madagascar](https://img.shields.io/badge/Madagascar-v3.0-blue)](https://github.com/ahay/src/tree/master) [![Build Status](https://travis-ci.com/Dirack/vfsa.svg?branch=master)](https://travis-ci.com/Dirack/vfsa)

![schematic representation of a Zero offset CRS surface](https://github.com/Dirack/vfsa/blob/master/images/crs.png)

The image above is a schematic representation of a zero offset CRS reflection traveltime surface (in green). This
CRS surface is determined by 3 parameters (RN, RNIP and BETA) associated with a normal ray (in red)
and with a CMP in the aquisition surface (P0 point, in red also).

The Very Fast Simulated Aneeling (VFSA) algorithm optimizes the search of these CRS parameters using the 
semblance between a CRS approximation surface and the reflection surface in the data (in blue) as a convergence
criteria. The main assumption is the CRS parameters that produce the best fit between these surfaces will be
the optimized ones.

### Releases

- [v1.1.1](https://github.com/Dirack/vfsa/releases/tag/v1.1.1) (Stable release)
  - New usage example, multi layers model.
- [v1.0](https://github.com/Dirack/vfsa/releases/tag/v1.0) (Stable release)
  - [Usage examples](https://github.com/Dirack/vfsa/tree/master/usage_examples)

### Contribute with the next version

* [v1.1.2](https://github.com/Dirack/vfsa/tree/develop/1.1.2).

### Dependencies

* The vfsa programs are designed for the Madagascar
seismic processing package. In order to use them, you should install the actual
[Madagascar stable version](http://www.ahay.org/wiki/Installation).

### Installation

* Follow the steps in the [Installation](https://github.com/Dirack/vfsa#installation) section of
our README to add the programs in the current version of your Madagascar package.