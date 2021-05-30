# vfsacrsnh_lib.h (The vfsacrsnh library)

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

# Compiling

```sh
cc clip.c -I$RSFROOT/include -L$RSFROOT/lib -lrsf -lm
```