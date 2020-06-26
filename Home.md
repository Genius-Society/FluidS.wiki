# Welcome to the FluidS wiki!

The core problems solved are as follows:

<div align=center> 
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w1.png"/>
</div>

Since the equations to be processed are made in two lines in real time, one is the velocity field and the other is the density field. And what we're going to end up visualizing is the latter. However, real-time updates of the former are also essential, because the latter's real-time updates need to be supported by the former.

## Core process

The solution flow for the speed field and the density field is as follows:

<div align=center>
    <b>Figure 1: Velocity field and density field solution process</b><br>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w2.png"/>
</div>

First, the source force item is handled, and the processing of it is also in the processing density field concentration supplement. If we assume that the external forceadded throughout the process does not change dramatically,

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w3.png"/>
</div>

is an excellent approximation within the Δt time interval and is highly compatible for interactive systems. The effect of force occurs only at the beginning of each moment.

Next, the convection terms are dealt with. Since the velocity field and density fields are solved similarly, the relatively complex velocity field is directly explained. It is precisely because of the existence of −(u · ∇)u that the Navier-Stokes equation becomes a nonlinear equation. Foster and Metaxas use the finite difference method when processing this term. Their algorithm can only guarantee stability when the time step is very small, the condition is ∆t < ∆τ/|u|, where delta t is the scale of the current computing grid. Here uses Stam's semi-Lagrangian characteristic line solution method. Convection item questions can be abstracted into the following form:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w4.png"/>
</div>

Where a is a scalar field, _**v**_ is a stable vector field and a0 is the initial field at time t=0. Use p(x0,t) to represent the characteristic line of the vector field v at time t=0 passing through the point x0:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w5.png"/>
</div>

Now let a(x0 ,t) = a(P(x0 ,t)) be the value of the field along the characteristic line passing through the point x0 at time t = 0. The rate of change of this quantity with time can be calculated by the following difference law chain:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w6.png"/>
</div>

This indicates that the value of this scalar is not consistent along the curve. In particular, we have a(x0, t) = a(x0, 0) = a0(x0). Therefore, the initial field and the characteristic line can completely define the solution to the convection problem. The field at a given time t and position x can be calculated by x back to the previous position along the characteristic line in real time to get the point x0, and then approximate the initial field at that point:

`a(P(x0, t), t) = a0(x0)`

We use this method to solve the convection equation of the fluid in the time interval [t, t + ∆t]. Where v = u(x, t) and a 0 is the velocity component of any fluid at time t. Use the above method to advance u1 to u2 as follows:


