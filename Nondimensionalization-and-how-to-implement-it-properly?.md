Although this is expressed in the user manual quickly, it is not fully explained for a person of lower order thought such as myself. I believe a few well explained examples would be really helpful for lower order thought persons (like myself) and new users that come from a dimensionalized space. Thoughts? Of course, I'll happily contribute.

----
Non-dimensionalization is a transformation of the dimensional parameters in the flow problem to non-dimensional units.  The physical/mathematical rationale is that the equations that govern fluid flow, Navier-Stokes and advection-diffusion in our case, don't have any physical constants in them.  Therefore, they are scale-invariant, e.g. we can increase all the length or time scales consistently and end up with the same flow.  This means that what we learn about small inviscid flows applies to larger viscous flows, and is why we can do wind-tunnel tests on scale models.  Each set of non-dimensional parameters defines a universal class of dimensional flow problems that have the same solution.

There are two additional reasons to do this computationally: 1) its a convenient way of organizing adjustable parameters in the flow problem and 2) it provides consistent normalization for floating point numbers, facilitating the use of absolute tolerances, e.g. `TOLHELM`.  In principle, flow solvers could be written to be robust rescaling.  In practice, most flow solvers, Nek5000 included, are the most robust when non-dimensionalized

The actual non-dimensional transformation is problem dependent and not completely unambiguous.  For example:is your length scale the diameter or radius of the pipe?  Here are some guidelines:
 1. The span-wise area of the flow should be about 1
 + The average flux should be about 1
 + The average density should be about 1
 + Increase the Reynolds number by decreasing the viscosity
 + Increase the Peclet number by decreasing diffusivity