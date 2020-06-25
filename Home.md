# Welcome to the FluidS wiki!

The core problems solved are as follows:

<div align=center> 
    <img width="605" src="https://github.com/george-chou/FluidS/raw/master/cover/w1.png"/>
</div>

Since the equations to be processed are made in two lines in real time, one is the velocity field and the other is the density field. And what we're going to end up visualizing is the latter. However, real-time updates of the former are also essential, because the latter's real-time updates need to be supported by the former.

## Core process

The solution flow for the speed field and the density field is as follows:

<div align=center>
    <b>Figure 1: Velocity field and density field solution process</b><br>
    <img width="605" src="https://github.com/george-chou/FluidS/raw/master/cover/w2.png"/>
</div>

First, the source force item is handled, and the processing of it is also in the processing density field concentration supplement. If we assume that the external forceadded throughout the process does not change dramatically,

u 1 (x) = u 0 (x) + ∆tf(x,t)



