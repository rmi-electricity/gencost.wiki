We are looking to estimate the following unit cost components:

Notation | Description |
| --- | --- |
|$fom_g$| fixed operations and maintenance for generator $g$, this is that part of costs that scales with the size of the generator ($/MW-yr) |
|$vom_g$| variable operations and maintenance for generator $g$, this is that part of costs that scales with the amount of energy the generator produces ($/MWh)|
|$som_g$| startup operations and maintenance for generator $g$, this is that part of costs that scales with the number of times the generator starts ($/MW-start) |


Our system contains large amounts of context, some important numerical ones are these:

Notation | Description |
| --- | --- |
|$K_{g}$| generator capacity (MW) for generator $g$ |
|$F_{g,y}$| generator capacity factor for generator $g$ in year $y$, effectively a utilization factor representing how much a generator actually produced divided by how much it could have produced in the same period. When multiplied by $K_g$ and the number of hours in a year (8760), we get the annual electricity production of generator $g$ in MW |
|$S_{g,y}$| the number of times a generator $g$ started up in year $y$ |

Our data is then $T_{g,y}$, the total non-fuel operation and maintenance cost for generator $g$ in year $y$. From that we can write an equation for costs which we can think of as an accounting identity:


$$T_{g,y}=fom_g  K_g + vom_g  K_g  F_{g,y} \times 8760 + som_g  K_g  S_{g,y}$$

We also need to deal with changes in overall price levels between years $I_y$ and variation in regional wage levels, $R_g$.

$$T_{g,y}=fom_g  K_g I_y R_g + vom_g  K_g  F_{g,y} I_y R_g \times 8760 + som_g  K_g  S_{g,y} I_y R_g $$

We can factor out $K_g$, $I_y$, $R_g$, from the right side, which turns $fom_g$ into a fixed term which might be convenient, it also simplifies analysis, I think.

$$\frac{T_{g,y}}{K_g I_y R_g}=fom_g + vom_g  F_{g,y} \times 8760 + som_g  S_{g,y}$$






