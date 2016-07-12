# Q: How do I select a turbulence model in Nek5000?

Models typically "live" in the .usr file. There is no turbulence model in the code itself, except a legacy k-eps. Not sure if this implementation is up-to-date and well tested. 

In turbChannel example. if `param(30) = 1`, then `ifuservp` is true, i.e., the uservp subroutine is being called which allows you to use the user-defined viscosity, in this case dynamic Smagorinsky based eddy viscosity.

Also, if `param(30) = 0`, nek5000 uses a filter-based model based on the values of param(101), param(103). It is a little unconventional, but it can also be treated as an LES model, damping out smaller scales of motion.

