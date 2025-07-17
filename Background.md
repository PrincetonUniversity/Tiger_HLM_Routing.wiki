# Hillslope-Link (HLM) Modeling Concept
The Tiger HLM is a distributed rainfall-runoff-streamflow model based on the original concept of HLM developed by the Iowa Flood Center (IFC) at the University of Iowa. The concept of HLM is that hydrologic processes are simulated by partitioning the landscape into self-contained hydrologic response units consisting of hillslopes that are connected to river channel links. This partitioning allows the formulation of a system of ordinary differential equations for all fluxes in the model that is solved to simulate streamflow at every river network link based on the scaling laws of river networks. For the routing component only a single ODE is implemented to convert runoff to streamflow. Here we provided a basic overview of the routing scheme. 


# Landscape Decomposition
Here, we can see a basic example of how the landscape is partitioned. Unlike a grid-based model, our approach uses a predefined structure for the hydrography. This is derived based on terrain models.

![decomposition](https://github.com/user-attachments/assets/3e44b593-90f0-4b7a-804b-fc40cbe12a6d)

# Tree Structure

Based on this structure, the routing model requires a tree structure to solve the ODE. Below is an example:

![network](https://github.com/user-attachments/assets/2484364f-7afc-4e32-8530-4b394dc329cf)


Therefore, we assume all river fluxes move down stream (towards 1)


Finally, for this code we utilized stream levels to group the links for parallel computation with OpenMP. For this example the levels would be as shown below:

![levels](https://github.com/user-attachments/assets/c329e363-fd54-4b47-a7e5-7205669191b7)

See the [Tutorials page](https://github.com/PrincetonUniversity/Tiger_HLM_Routing/wiki/Tutorial) and [Parameters page](https://github.com/PrincetonUniversity/Tiger_HLM_Routing/wiki/Parameters) for an example of using networkx to compute the corresponding levels for a stream network. 

# Nonlinear Routing Equation
### Equation
The non-linear routing model transports runoff to the channels and is defined as:

$\frac{dQ}{dt} = \frac{V_0}{(1-\lambda)L}(\frac{Q}{Q_r})^{\lambda_1}(-Q + (R_{surface} + R_{subsurface})A_h + Q_{in})$

where components are defined as:
- $Q$: Discharge at the current stream link ($m^3$/s)
- Hillslope area ($A_h$, sq. km)
- Stream segment length ($L$, km)
- Discharge exponent ($\lambda_1$, dimensionless)

### Derivation of equation



