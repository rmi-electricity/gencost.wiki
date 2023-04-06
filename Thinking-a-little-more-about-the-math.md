We are looking to estimate the following unit cost components:

Notation | Units | Range | Description | 
| --- | --- | --- | --- |
|$fom_g$| ($/MW-yr) | $0 < fom_g < 10^{6}$ |fixed operations and maintenance for generator $g$, this is that part of costs that scales with the size of the generator | 
|$vom_g$| ($/MWh)| $0 < vom_g < 10^{3}$ | variable operations and maintenance for generator $g$, this is that part of costs that scales with the amount of energy the generator produces | 
|$som_g$| ($/MW-start) | $0 < som_g < 10^{5}$ | startup operations and maintenance for generator $g$, this is that part of costs that scales with the number of times the generator starts | 

Our system contains large amounts of context, some important numerical ones are these:

Notation | Units | Range | Description |
| --- | --- | --- | --- |
|$K_g$| MW | $1 < K_g < 10^{4}$ | generator capacity for generator $g$ | 
|$F_{g,y}$| unitless | $0 < F_{g,y} < 1$ |generator capacity factor for generator $g$ in year $y$, effectively a utilization factor representing how much a generator actually produced divided by how much it could have produced in the same period. When multiplied by $K_g$ and the number of hours in a year (8760), we get the annual electricity production of generator $g$ in MW | 
|$S_{g,y}$| starts/yr | $0 < S_{g,y} < 10^5$ | the number of times a generator $g$ started up in year $y$ | 

Our data is then $T_{g,y}$, the total non-fuel operation and maintenance cost for generator $g$ in year $y$. From that we can write an equation for costs which we can think of as an accounting identity:


$$T_{g,y}=fom_g  K_g + vom_g  K_g  F_{g,y} \times 8760 + som_g  K_g  S_{g,y}$$

We also need to deal with changes in overall price levels between years $I_y$ and variation in regional wage levels, $R_g$.

$$T_{g,y}=fom_g  K_g I_y R_g + vom_g  K_g  F_{g,y} I_y R_g \times 8760 + som_g  K_g  S_{g,y} I_y R_g $$

We can factor out $K_g$, $I_y$, $R_g$, from the right side, which turns $fom_g$ into a fixed term which might be convenient, it also simplifies analysis, I think.

$$\frac{T_{g,y}}{K_g I_y R_g}=fom_g + vom_g  F_{g,y} \times 8760 + som_g  S_{g,y}$$


We may be able to break up $T_{g,y}$ into sub-components, however we don't view these components as being useful to infer $fom_g$, $vom_g$, and $som_g$. The category that might be reliable is the total wage cost $W_{g,y}$, allowing something like this.

$$\frac{T_{g,y} - W_{g,y}}{K_g I_y } + \frac{W_{g,y}}{K_g I_y R_g} =fom_g + vom_g  F_{g,y} \times 8760 + som_g  S_{g,y}$$


In addition to these strict cost relationships, there are other factors that influence cost about which we have data:

| Factor | Description |
| --- | --- | 
| generator age | |
| combustor type | |
| emission controls | |
| more...| |


Some stuff from the previous model...### 


$$fom_{ST} = f(median cf category, wage scale, capacity, gas dummy, oil dummy, pollution control costs, age relative to average, pulverized coal, supercritical)$$

$$vom_{ST} = f(median\textunderscore cf category, wage scale, generation, gas dummy, oil dummy, pollution control costs, age relative to average, age of observation,CHP, fluidized bed, supercritical)$$


