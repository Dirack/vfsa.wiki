# vfsacrsnh_lib.c (vfsacrsnh functions implementation)

## Macro definition and signal function

The macro definitions and macro definition of the signal function documentation is available
in [Macro definition](https://github.com/Dirack/vfsa/wiki/Developer#macro-definition) and
[Signal function](https://github.com/Dirack/vfsa/wiki/Developer#signal-function) sections.

## getRandomNumberBetween0and1

This functions returns a float number between 0 and 1. It uses the function rand() that returns a random
value from 0 to RAND_MAX constant defined in **stdlib.h** as follows:

```c
/* The largest number rand will return (same as INT_MAX).  */
#define RAND_MAX        2147483647
```

To limit the range of the values we use the following:

```c
rand()%1000
```

That will limit the range of the interval from 0 to 1000. To keep the random number between 0 and 1 we divide
the result by 1000 again. And because we need more precision we cast it to float before this division:

```c
return (float) rand()%1000/1000;
```

[:arrow_up: Back to top](https://github.com/Dirack/vfsa/wiki/Developer2#vfsacrsnh_libc-vfsacrsnh-functions-implementation)

## getVfsaIterationTemperature

## disturbParameters

## nonHyperbolicCRSapp

## semblance