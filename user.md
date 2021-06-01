# User documentation

## sfvfsacrsnh

sfvfsacrsnh < in.rsf > out.rsf om0=0.0 dm0=0.1 nm0=1 v0=1.5 ot0=0.0 dt0=0.1 nt0=1 c0=0.5 temp0=10 repeat=1 verb=0

The program receives a seismic data cube organized in the following coordinates: n1 is the time, n2 is the offset, n3 is the
CMP. The output of the program is the parameters cube organized in n1 is the 8 parameters and n2 is the parameters index in for
each t0, m0 pair in the order and sampling determined by om0, dm0, nm0 and ot0, dt0, nt0 parameters passed through command line.

The v0 parameter is the near surface velocity of the model (used in CRS method) and input parameters temp0 (VFSA initial temperature) and C0 (VFSA damping factor) are control parameters to tune the VFSA algorithm for specific problems chosen arbitrarily.
The repeat parameter is used to run VFSA more than once and to get the best parameters value from those attempts and verb is the verbose parameter. 

The following is an example of calling sfvfsacrsnh in a SConstruct:

```py
# Very Fast Simulated Aneelling Global Optimization (VFSA)
Flow('crsParameters','dataCube',
        '''
        vfsacrsnh om0=%g dm0=%g nm0=%d ot0=%g dt0=%g nt0=%d v0=%g verb=y repeat=%d
        ''' % (om0,dm0,nm0,ot0,dt0,nt0,v0,repeat))
```

For more details, please check out our [usage examples](https://github.com/Dirack/vfsa/tree/master/doc/usage).

## sfnhcrssurf

sfnhcrssurf < in.rsf param=par.rsf > out.rsf m0=0 v0=1.5 t0=1.5 verb=0
