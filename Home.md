# Very Fast Simulated Annealing global optimization of zero offset CRS parameters (VFSA)

[This program is available in the Madagascar package! Version 3.0](https://github.com/ahay/src/tree/master/user/dirack)

[![Github release](https://img.shields.io/github/v/release/Dirack/vfsa)](https://github.com/Dirack/vfsa/releases/latest) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0) [![Madagascar](https://img.shields.io/badge/Madagascar-v3.0-blue)](https://github.com/ahay/src/tree/master) [![Build Status](https://travis-ci.com/Dirack/vfsa.svg?branch=master)](https://travis-ci.com/Dirack/vfsa)

The Very Fast Simulated Annealing (VFSA) algorithm optimizes the global search of the CRS parameters (RNIP, RN and BETA) throughout fitting the reflection data with the non-hiperbolic common reflection surface (CRS) approximation surface. The algorithm uses the semblance between the CRS approximation surface and the reflection surface in the seismic data as a convergence criterion. The main assumption of this algorithm is that the CRS parameters, RN, RNIP, and BETA that produce the best fit between these surfaces will be the optimized ones.

The program _sfvfsacrsnh_ uses VFSA global optimization to obtain the CRS parameters. This program uses the non-hyperbolic CRS traveltime approximation in the process to fit the data. After CRS parameters inversion, _sfnhcrssurf_ program can be used to build the non-hyperbolic CRS surface that best fits the data for RN, RNIP, and BETA given.

### Dependencies

* The vfsa programs are designed for the Madagascar seismic processing package. In order to use them, you should install the actual
[Madagascar stable version](http://www.ahay.org/wiki/Installation).

* You should also install the vfsa package in your local Madagascar version if it is not already available. So, follow the steps in the [Installation](https://github.com/Dirack/vfsa#installation) section of our README to add the vfsa programs in the current version of your Madagascar package.

* You can also watch this tutorial of ["how to install your programs in your local Madagascar version"](https://youtu.be/3Kkh0KF_4G8) on Youtube (In Portuguese).