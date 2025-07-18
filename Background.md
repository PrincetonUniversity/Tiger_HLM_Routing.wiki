## Hillslope-Link (HLM) Modeling Concept
Tiger HLM is a distributed rainfall-runoff-streamflow model based on the original concept of HLM developed by the Iowa Flood Center (IFC). The concept of HLM is that hydrologic processes are simulated by partitioning the landscape into self-contained hydrologic response units consisting of hillslopes that are connected to river channel links. This partitioning allows the formulation of a system of ordinary differential equations for all fluxes in the model that is solved to simulate streamflow at every river network link based on the scaling laws of river networks. For the routing component only a single ODE is implemented to convert runoff (surface+subsurface) to streamflow. Here we provided a basic overview of the routing scheme. 


## Landscape Decomposition
Here, we can see a basic example of how the landscape is partitioned. Unlike a grid-based model, our approach uses a predefined structure for the hydrography. This is derived based on terrain models.

![decomposition](https://github.com/user-attachments/assets/3e44b593-90f0-4b7a-804b-fc40cbe12a6d)

## Tree Structure

Based on this structure, the routing model requires a tree structure to solve the ODE. Below is an example:

![network](https://github.com/user-attachments/assets/2484364f-7afc-4e32-8530-4b394dc329cf)


Therefore, we assume all river fluxes move down stream (towards 1)

Finally, for this code we utilized stream levels to group the links for parallel computation with OpenMP. For this example the levels would be as shown below:

![levels](https://github.com/user-attachments/assets/c329e363-fd54-4b47-a7e5-7205669191b7)

See the [Tutorials page](https://github.com/PrincetonUniversity/Tiger_HLM_Routing/wiki/Tutorial) and [Parameters page](https://github.com/PrincetonUniversity/Tiger_HLM_Routing/wiki/Parameters) for an example of using networkx to compute the corresponding levels for a stream network. 

## Nonlinear Routing Equation
### Equation
The non-linear routing model transports runoff to the channels and is defined as:

$$
\frac{dQ}{dt} = \frac{v_o}{(1-\lambda_1)L}(\frac{Q}{Q_r})^{\lambda_1}(-Q + (R_{total})A_h + Q_{in})
$$

where the components are defined as:
- discharge:
  - $Q$: Discharge at a given stream link ($m^3/s$)
  - $Q_{in}$: Upstream discharge for a given stream link ($m^3/s$)
  - $Q_r$: Discharge normalizing constant defined as 1 $m^3$/s
- hillslope-link specific parameters:
  - $v_o$: Reference channel velocity ($m^2$/s)
  - $A_h$: Hillslope area ($km^2$)
  - $L$: Stream segment (link) length ($km$)
  - $\lambda_1$: Discharge exponent ($\lambda_1$, dimensionless)
- forcing input:
  - $R_{total}$: Total runoff defined as combination of surface and subsurface runoff for a given hillslope ($mm/hr$)

### Derivation 
The equation a simplified form of the momentum conservation equation at the hillslope link level. A control volume approach is applied to each hillslope-link using mass conservation to determine the change in channel storage as the incoming flow from upstream, hillslope runoff, and the outflow at the link. This can be defined as: 

$$
\frac{dS(t)}{dt} = -Q(t) + (R_{total}*A_h)(t) + Q_{in}(t)
$$  

The outflow from a channel link can be determined assuming the cross-sectional area and flow depth is uniform over the link resulting in the following equations:

$$
S(t) = a_{c} L
$$

$$
Q(t)=a_c v_c(t)
$$

Substituting in for $a_c$:

$$
Q(t) = v_c(t)\frac{S(t)}{L}
$$

Next, we define $v_c(t)$ using the velocity-discharge power law relationship:

$$
v_c(t) = v_o * \left( \frac{Q(t)}{Q_r} \right )^{\lambda_1}
$$

Substituting velocity into the discharge equation:

$$
Q(t) = v_o * \left( \frac{Q(t)}{Q_r} \right )^{\lambda_1} \frac{S(t)}{L} 
$$

Rearranging for $Q(t)$:

$$
Q(t)^{1-\lambda_1} = \frac{v_o}{L} * \left( \frac{1}{Q_r} \right )^{\lambda_1} S(t)
$$

Now, we can define the ODE as:

$$
\frac{dQ(t)}{dt} = Q'(t)
$$ 

The equations above we can differentiate w.r.t to time:

$$
\frac{d}{dt} \left [Q(t)^{1-\lambda_1} \right ] = \frac{d}{dt} \left [ \frac{v_o}{L} * \left( \frac{1}{Q_r} \right )^{\lambda_1} S(t) \right ]
$$

the left side becomes: 

$$
(1-\lambda_1)Q(t)^{-\lambda_1}\frac{dQ(t)}{dt}
$$

the right side becomes: 

$$
\frac{v_o}{L} * \left( \frac{1}{Q_r} \right )^{\lambda_1} \frac{dS(t)}{dt}
$$

solving for $\frac{dQ(t)}{dt}$: 

$$
\frac{dQ(t)}{dt} = \frac{v_o}{(1-\lambda_1)L} * \left( \frac{Q(t)}{Q_r} \right )^{\lambda_1} \frac{dS(t)}{dt}
$$

Finally, substituting in for $\frac{dS(t)}{dt}$:

$$
\frac{dQ(t)}{dt} = \frac{v_o}{(1-\lambda_1)L} * \left( \frac{Q(t)}{Q_r} \right )^{\lambda_1} (-Q(t) + (R_{total}*A_h)(t) + Q_{in}(t))
$$

The original derivation of the equations can be found in [Ayalew et al. 2014](https://doi.org/10.1016/j.advwatres.2013.11.010). One difference is we use the power-law relationship for velocity-discharge that does not include drainage area. 