Welcome to the pnptransport wiki!

This repository provide source code to simulate the movement of charged through MIS and MIS related structures. It has been developed with the particular interest of modeling the transport of Na through the anti-reflective coating (ARC) and into the n-type emitter of p-Si silicon modules. The purpose of this is to relate the ingress of sodium in silicon modules to the formation of shunts leading to potential-induced degradation (PID).

The model solves the coupled Poisson-Nernst-Planck system of equations in the SiNx layer (ARC) of the device and a pure diffusion system in the silicon emitter, where it is assumed that the electric field is negligible due to the large concentration of carriers. 

Due to the discontinuity in both, the equilibrium concentration and the the diffusion coefficient of Na in both layers, segregation can not be neglected. This is introduced by a first order kinetics segregation flux between the SiNx and the n+ emitter:

<img src="https://render.githubusercontent.com/render/math?math=J = h\left[C_{SiN}(x=x_L) - \frac{C_{Si}(x=x_L)}{m}\right]">
