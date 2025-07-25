## Elastic Scattering: Input Without Couplings

This input corresponds to the angular distribution calculation considering only the elastic channel, without any coupling to excited states.
```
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
```
## Elastic Scattering: Input With Excited State Couplings

This input includes couplings to the first few excited states of both the projectile and the target to account for inelastic contributions to the angular distribution.
```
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
```
## Fusion
```
12C+12C                                                                    
NAMELIST
 &FRESCO  hcm=0.020 rmatch=25.000 rintp=0.02
     hnl=0.060 
     jtmin=0.0 jtmax=100.0 absend=-1.0000 dry=F 
     thmin=10.00 thmax=-100.00 thinc=0.50 koords=0 kqmax=0 
!     cutl=2.0 cutr=0.00 cutc=0.0
     cutl=-2.
     ips=0.00001  it0=0 iter=0 fatal=T iblock=1 pade=1 nosol=F psiren=T
     chans=1 xstabl=1 pel=1 exl=1  bpm=2 smats=4 kfus=1 nfus=7
     elab(1:3)= 1. 10. 0 nlab(1:3)= 100 0 0   fatal=F/
!     elab = 21.  /

 &PARTITION namep='12C' massp= 12. zp=6 nex=1 pwf=T                 
            namet='12C' masst=12. zt=6. qval=0.0000/               
 &STATES jp= 0.0 ptyp= 1 ep=  0.0000  cpot=  1                                  
         jt= 0.0 ptyt= 1 et=  0.0000 copyt=-1/  
 &STATES copyt=1
         jp=2.0 bandp=1 ep=4.439 cpot=1 /  
 &STATES copyt=1
         jp=0.0 bandp=1 ep=7.654 cpot=1 /          
 &STATES copyt=1
         jp=3.0 bandp=-1 ep=9.641 cpot=1 /  
 &STATES copyp=1                     cpot=1                                  
         jt=2.0 bandt=1 et=4.439 cpot=1 /   
 &STATES copyp=1
         jt=0.0 bandt=1 et=7.654 cpot=1 /
 &STATES copyp=1
         jt=3.0 bandt=-1 et=9.641 cpot=1 /   
 &partition /   ! END OF DEFINING !PARTITIONS                                                                                                                    
 &pot kp= 1 type= 0                                                             
      p(1:3)=  12.000 12.0000  1.06 /
 &POT kp=1 type=12 shape=10  p1=1. p2=1. p3=1. p7=1.  / 
   &step ib= 1 ia= 2 k=2 str= 6.30    /                                
   &step ib= 2 ia= 1 k=2 str= 6.30    /  
   &step ib= 1 ia= 3 k=3 str= 15.8    /                            
   &step ib= 3 ia= 1 k=3 str= 15.8    /
   &step ib= 1 ia= 4 k=2 str= 1.26    /                                      
   &step ib= 4 ia= 1 k=2 str= 1.26    /
 &POT kp=1 type=13 shape=10  p1=1. p2=1. p3=1. p7=1.  / 
   &step ib= 1 ia= 6 k=2 str=  6.0907     /                                      
   &step ib= 6 ia= 1 k=2 str=  6.0907     /
   &step ib= 1 ia= 7 k=3 str=  38.4708    /                                      
   &step ib= 7 ia= 1 k=3 str=  38.4708    /
   &step /
 &pot kp= 1 type= 1 itt=F shape= 9                                              
      p(1:3)=    1.  0.  1.0600 /          ! p2 diferente de zero (deforma imaginario)
 &POT kp=1 type=12 shape=10  p1= 1. p2= 1. p3= 1. p7=1.  /   
   &step ib= 1 ia= 2 k=2 str= 1.42    /                                   
   &step ib= 2 ia= 1 k=2 str= 1.42    /  
   &step ib= 1 ia= 3 k=3 str= 1.66    /                  
   &step ib= 3 ia= 1 k=3 str= 1.66    /
   &step /
 &POT kp=1 type=13 shape=10  p1= 1. p2= 1. p3= 1. p7=1.  /   
   &step ib= 1 ia= 6 k=2 str=  0.96     /                                      
   &step ib= 6 ia= 1 k=2 str=  0.96     /
   &step /
! &pot kp= 1 type= 1 shape=-9 p1=0.  p2=0.78	 p3=1.06 /     ! p2= norma do imaginario 
 &pot kp= 1 type= 1
      p(1:7)=    0.000  0.0000  0.0000 50.000  1.000  0.200  0.0000 /   ! Imag Interno                   
 &pot /   ! END OF DEFINING POTENTIALS                                          

 &overlap /   ! END OF DEFINING OVERLAPS
 
 &coupling /
```