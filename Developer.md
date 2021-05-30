# vfsacrsnh_lib.h (The vfsacrsnh library)

This is the header with macro definitions and prototypes of the functions implemented in 'vfsacrsnh_lib.c'.

## Macro definition

The vfsa uses macro definition to establish the parameters search window for RN, RNIP and BETA. These windows are defined with
MIN, MAX values and APERTURE for each parameter in the following macros.

* BETA search window:

```c
#define Beta_MAX 1
#define Beta_MIN -1
#define BETA_APERTURE Beta_MAX-Beta_MIN
```

* RNIP search window:

```c
#define Rnip_MAX 4
#define Rnip_MIN 0
#define RNIP_APERTURE Rnip_MAX-Rnip_MIN
```

* RN search window:

```c
#define Rn_MAX 5
#define Rn_MIN 0
#define RN_APERTURE Rn_MAX-Rn_MIN
```

The stacking window (number of samples to stack) in h and m is defined with the following macros:

```c
#define hMAX 50
#define mMAX 50
```

And the number of iterations in VFSA algorithm is defined in ITMAX macro:

```c
#define ITMAX 3000
```

## Signal function

The signal function is also defined using pre-processor macros to avoid function calls.
In math, the signal function returns the signal of a real number. Returns 1 if s is a
positive number or zero, and -1 otherwise. 

```c
#define signal(s) ((s<0)?(-1.):(1.))
/*< Signal function >*/
```

## Other functions

- **getRandomNumberBetween0and1** returns a random number between 0 and 1 to be used in the VFSA parameters disturbance and in the Metropolis criteria.

```c
float getRandomNumberBetween0and1();
/*< Function to get a random number between 0 and 1 >*/
```

- **getVfsaIterationTemperature** returns a temperature value for each VFSA iteration. VFSA is based on a cooling schedule of a solid in a heat bath, this function simulates the temperature of each state during the annealing.

```c
float getVfsaIterationTemperature(int iteration,float dampingFactor,float inicialTemperature);
/*< Temperature function for VFSA algorithm >*/
```

- **disturbParameters** disturbs the parameter vector of the previous VFSA iteration for a given temperature.

```c
void disturbParameters(float temperature, float* disturbedParameter, float* parameter);
/*< Disturb parameters of the previous iteration >*/
```

- **nonHyperbolicCRSapp** calculate the non-hyperbolic CRS traveltime surface.

```c
void nonHyperbolicCRSapp(float t[2*mMAX+1][hMAX], float m0, float dm, float om, float dh, float oh, float t0, float v0, float RN, float RNIP, float BETA);
/*< Non hyperbolic CRS approximation (FOMEL; KAZINNIK, 2013) >*/
```

- **semblance** calculate semblance between the non-hyperbolic CRS surface and the reflection data.

```c
float semblance(float m0, float dm, float om, float oh, float dh, float dt, int nt,float t0, float v0,float RN, float RNIP, float BETA, float*** t);
/*< Semblance: Non Hyperbolic CRS approximation with data >*/
```