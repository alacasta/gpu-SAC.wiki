_Welcome to the gpu-SAC wiki!_

In this section, GPU-SAC computational performance is detailed. The original benchmark includes grids of 
* 8x8
* 16x16
* 32x32
* 64x64
* 128x128
* 265x256
* 512x512 

To benchmark the implementation, it is required to modify sac_define.h as

```C
#define RANDOMRAIN 1
#define SILENTMODE 1
```


Please, feel free to include your results as you prefer. **note** So that make possible evolution tracking, not only hardware but also date of the test may be included.

***

**Hardware** Nvidia Titan Black
**Date** 08/19/2015

Grid Width | Time (s)
---------- | ---------
**8**      | _0.000683 s._
**16**     | _0.000776 s._
**32**     | _0.001217 s._
**64**     | _0.003096 s._
**128**    | _0.010302 s._
**256**    | _0.039120 s._
**512**    | _0.155742 s._

***

**Hardware** Intel Core i7 4770 @ 3.40 GHz
**Date** 08/19/2015

Grid Width | Time (s)
---------- | ---------
**8**      | _0.038443 s._
**16**     | _0.146377 s._
**32**     | _0.589446 s._
**64**     | _2.347642 s._
**128**    | _9.469161 s._
**256**    | _38.111941 s._
**512**    | _167.740118 s._