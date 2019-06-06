## Disclaimer:

This software is delivered in support of the paper:

**Alexey N Medvedev, Jean-Charles Delvenne, Renaud Lambiotte, _Modelling structure and predicting dynamics of discussion threads in online boards,_ Journal of Complex Networks, 2019, https://doi.org/10.1093/comnet/cny010** 

The software in general follows the notation presented in the paper.

Current version assumes that a **discussion tree** is given as a networkx.Graph() object with node attributes `{'created': creation time of the node, 'root': is the node a root of the tree}`. No edge attributes are assumed.

Implementation of the inference is given using Maximum Loglikelihood Estimation method. Optimization is performed using `scipy.optimize.minimize` with 'L-BFGS-B' constrained optimization method with constraints on function parameters to remain positive.

Implementation of the generation is done using thinning algorithm for simulation of non-homogeneous Poisson processes described in **P. A. W. Lewis and G. S. Shedler. _Simulation of nonhomogeneous poisson processes by thinning._ Naval Research Logistics, 26(3):403–413, 1979.**

Enjoy!
