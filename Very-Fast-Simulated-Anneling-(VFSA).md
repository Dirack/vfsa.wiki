## What is Very Fast Simulated Annealing (VFSA)?

"In optimization problems such as those that occur in geophysical inverse problems, the energy function is defined with the error function 
E(m). The error is a function of the possible geophysical models and takes on different configurations or models. We are interested in
finding the state (or model) m for which this error is minimum.
Simulated Annealing (SA) is implemented using a computer algorithm that mimics the physical annealing process to find the global
minimum energy state." (Sen and Stoffa, 1995)

We adapt the VFSA algorithm to be used in zero-offset Common Reflection Surface (CRS) parameters optimization. The error function
E(m) will be the Semblance function between a CRS traveltime approximation and the seismic data. Because the CRS traveltime approximation
is a function of the model parameters m={RN,RNIP,BETA}, parameters that produce the best fit will be the optimized ones.

For more details, please refer to the the book **Global optimization methods in geophysical inversion, M. Sen, P.L. Stoffa,  1995**.
