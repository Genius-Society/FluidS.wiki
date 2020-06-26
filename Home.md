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
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w3.PNG"/>
</div>

is an excellent approximation within the Δt time interval and is highly compatible for interactive systems. The effect of force occurs only at the beginning of each moment.

Next, the convection terms are dealt with. Since the velocity field and density fields are solved similarly, the relatively complex velocity field is directly explained. It is precisely because of the existence of −(u · ∇)u that the Navier-Stokes equation becomes a nonlinear equation. Foster and Metaxas use the finite difference method when processing this term. Their algorithm can only guarantee stability when the time step is very small, the condition is ∆t < ∆τ/|u|, where delta t is the scale of the current computing grid. Here uses Stam's semi-Lagrangian characteristic line solution method. Convection item questions can be abstracted into the following form:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w4.PNG"/>
</div>

Where a is a scalar field, _**v**_ is a stable vector field and a0 is the initial field at time t=0. Use p(x0,t) to represent the characteristic line of the vector field v at time t=0 passing through the point x0:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w5.PNG"/>
</div>

Now let a(x0 ,t) = a(P(x0 ,t)) be the value of the field along the characteristic line passing through the point x0 at time t = 0. The rate of change of this quantity with time can be calculated by the following difference law chain:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w6.PNG"/>
</div>

This indicates that the value of this scalar is not consistent along the curve. In particular, we have a(x0, t) = a(x0, 0) = a0(x0). Therefore, the initial field and the characteristic line can completely define the solution to the convection problem. The field at a given time t and position x can be calculated by x back to the previous position along the characteristic line in real time to get the point x0, and then approximate the initial field at that point:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w7.PNG"/>
</div>

We use this method to solve the convection equation of the fluid in the time interval [t, t + ∆t]. Where v = u(x, t) and a 0 is the velocity component of any fluid at time t. Use the above method to advance u1 to u2 as follows:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w8.PNG"/>
</div>

Next, the viscous term is dealt with. Since the relationship between the two-dimensional viscous term and the one-dimensional diffusion term is simply a one-dimensional relationship, the solution of the viscous term is the solution of the diffuse term of each component. In the previous introduction, it was also mentioned that it can be processed by Gauss-Seidel iteration, namely:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w9.PNG"/>
</div>

Where I is the unit operator. When the diffusion operator is discretized, solving this format requires solving a sparse linear system to get u3. The last thing that needs to be done is to introduce a projection operator to make the obtained field a passive field, so that u3 can be used for u0 at the next moment. To solve the above problem, we need to start with the Helmholtz-Hodge decomposition. For any vector field w can be decomposed into the following form:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w10.PNG"/>
</div>

Where u is a passive field and q is a scalar field. According to this conclusion, we define a projection operator P so that any vector field w can be projected to the part with a divergence of 0, that is, u = Pw. The construction of this operator can be obtained by multiplying the gradient operator on both sides of the above formula at the same time:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w11.PNG"/>
</div>

At this time, a Poisson equation about the scalar field q is obtained with Neumann boundary conditions ∂q/∂n = 0 on ∂D. The process of solving is the process of calculating u projection:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w12.PNG"/>
</div>

Applying this projection operator to both sides of the original Navier-Stokes equation gives a simple equation about the velocity field:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w13.PNG"/>
</div>

According to the above description, the projection process for this step is transformed into a problem to solve the Poisson equation, namely:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w14.PNG"/>
</div>

After discretization of the Poisson problem, a sparse linear system is obtained with a solution complexity of O(N). Since the entire process is calculated in the ∆t time period, the operation efficiency of the algorithm is also critical. For the operation processing of the aforementioned operators, we use the FFT algorithm. Fourier transform is often used to deal with periodic boundary conditions The problem, our current problem is a special simple situation. Periodicity allows us to map the velocity field to Fourier space:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w15.PNG"/>
</div>

The gradient operator ∇ in Fourier space can be equivalent to multiplying by ik, where i^2 = −1. In this way, the calculation of the previous diffusion operator and projection operator will become very simple:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w16.PNG"/>
</div>

Where k = |k|. The operator P maps the vector w(k) to a region that is relatively regular for wavelet k. The Fourier transform of the velocity in the passive field therefore always remains orthogonal to the wavelet. The diffusion operator can be regarded as a filter whose attenuation is proportional to the time step and the viscosity coefficient. Therefore, we can completely convert the solution operator into two routes. Both are optimized with the following O(NlogN) complexity FFT algorithm:

<div align=center>
    <img width="415" src="https://github.com/george-chou/FluidS/raw/master/cover/w17.PNG"/>
</div>

The last task is to embed the adaptive grid algorithm into each solution plate. As mentioned earlier, the density gradient is used as a criterion: if the density gradient at the center of a block exceeds the threshold, the mesh subdivides and solves the problem, and according to the level of the density gradient, you can determine how many levels the area needs to be subdivided, so that it is determined to iterate on until the highest density gradient is completed.