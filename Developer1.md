# Mnhcrssurf.c (the utilitarian to build non-hyperbolic CRS surfaces)

The program _sfnhcrssurf_, generated with _Mnhcrssurf.c_ source, builds a non-hyperbolic CRS traveltime surface for RN, RNIP and BETA parameters.

## RSF input/output files

The program reads a template of the traveltime surface from stdin file "in", its dimensions will be the same of the output file,
but it's values are not read. This file is only a template to offer dimensions to the program without using command line parameters.
The output file "out" is the traveltime surface for RN, RNIP and BETA that are read from "par" file. The first 3 values in "par" file
should be RN, RNIP and BETA respectively. 

```c
/* RSF files I/O */
sf_file in; // Traveltime surface with the output dimensions
sf_file out; // Non-hyperbolic traveltime surface output
sf_file par; // RN, RNIP and BETA parameters
```

The logic of the program is straightforward. It loops through h and m coordinates of the traveltime surface and 
it calculates the traveltime function for each t(m,h) using the [non-hyperbolic CRS formula](https://github.com/Dirack/vfsa/wiki/Non-hyperbolic-CRS#the-non-hyperbolic-crs-traveltime-approximation). 

After the main loop it prepares the axis of the output file "out" (ax, ay and az) and it writes them in the "out" file.

```c
/* axis = sf_maxa(n,o,d)*/
ax = sf_maxa(nh, oh, dh);
ay = sf_maxa(nm, om, dm);
az = sf_maxa(1, 0, 1);

/* sf_oaxa(file, axis, axis index) */
sf_oaxa(out,ax,1);
sf_oaxa(out,ay,2);
sf_oaxa(out,az,3);
sf_floatwrite(t[0],nh*nm,out);
```