## Elastic Scattering: Input Without Couplings

This input corresponds to the angular distribution calculation considering only the elastic channel, without any coupling to excited states.

12C+12C - elastic scattering
0.03    30.0    0.30 
  0.100.-1.000  F
0   0.  -180.    1.0      -3.0
0.01       0-9 1  30 110                 
 1 0 3 0 1 1 0 0 1 0 0 0 1
 12-C    12.00   6.0       1  12-c    12.00     6.0     0.00
0.0   +1 0.0               1  0.0 -1+1 0.0

  1 0  0 12.    12.0     1.2
  1 1  9  1.0   0.00     1.2
  1 1  9  0.0   0.78     1.2
0
0
   0   1   1
21.0


1.0          100   10.0   

## Elastic Scattering: Input With Excited State Couplings

This input includes couplings to the first few excited states of both the projectile and the target to account for inelastic contributions to the angular distribution.

12C+12C - elastic scattering
0.03    30.0    0.30 
  0.100.-1.000  F
0   0.  -180.    1.0      -3.0
0.01       0 8 1  30 110                 
 1 0 3 0 1 1 0 0 1 0 0 0 1
 12-C    12.00   6.0       8  12-c    12.00     6.0     0.00
0.0 -1+1 0.0               1  0.0 -1+1 0.0
2.0   +1 4.44              1       1
0.0   +1 7.65              1       1
3.0   -1 9.64              1       1
     1                     1  2.0   +1 4.44
     1                     1  0.0   +1 7.65
     1                     1  3.0   -1 9.64
     2                     1       5

  1 0  0 12.   12.0     1.2
  110           6.23
  111           6.23
  1 1  9  1.0   0.00     1.2
  110           1.59
  111           1.59
  1 1  9  0.0   0.78     1.2
0
0
   0   1   1
21.0