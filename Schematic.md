# A schematic of the proposed metric estimation process

## Description
- Waterfall: The gencost python code that prepares the various combinations of data to be used throughout gencost. It produces 3 outputs which share nearly all the same columns.
  - `data_by_subpant`: The core of power plant data for which we have all variables and so can be used in the regressions to determine the coefficients. Parts of this data are grouped at the subplant level, and some at the pf_subplant level.
  - `hist_data`: Historical data, similar to previous but it includes power plants for which certain data is missing so must be excluded from `data_by_subplant`. This data is at the generator level.
  - `ep_data`: Eternal present data, largely the same as `hist_data` except that in cases where plants began operation after our dataset begins or changed fuel source, we adjust or add data for past years so that each generator operates in all years as it might have if its characteristics were as they are today.
- ML
  - Clustering
  - Regression
- Metric Estimation: This process takes in coefficients and the cluster definitions from ML and combines it with each dataset from `waterfall` to either validate itself and ML (in the case of `data_by_subplant`) or create final `hist_metrcs` and `ep_metrcs` from `hist_data` and `ep_data` respectively.
  - This process must calculate the following key metrics `vom_per_mwh`, `fom_per_kw`, `som_per_kw`.
  - In the validation step we follow the same process but add a check to verify the following: 


$$\texttt{real\\_opex} = $$

$$ \texttt{vom\\_per\\_mwh} \times \texttt{gross\\_generation\\_mwh}$$

$$ + 1000 \texttt{fom\\_per\\_kw} \times \texttt{capacity\\_mw}$$

$$ \quad + 1000\texttt{som\\_per\\_kw} \times \texttt{generator\\_starts} \times \texttt{capacity\\_mw}$$


Or in the R variables.

$$\texttt{real\\_opex} = $$

$$ \texttt{real\\_variable\\_opex\\_per\\_MWh\\_est} \times \texttt{gross\\_generation\\_mwh}$$

$$ + 1000 \texttt{real\\_fixed\\_opex\\_per\\_kW\\_no\\_starts\\_est} \times \texttt{capacity\\_mw}$$

$$ \quad + 1000\texttt{real\\_opex\\_per\\_kW\\_start} \times \texttt{generator\\_starts} \times \texttt{capacity\\_mw}$$


## Clusters defined by subplant

```mermaid

flowchart TD
    A{Waterfall} --> |data_by_subplant| Clu{Clustering}
    Clu --> |clusters| F{Regression}
    Clu --> |clusters| ME
    F --> |coef| ME
    A --> | data_by_subplant | ME{Metric Est}
    A --> |hist_data| ME
    A --> |ep_data| ME
    ME --> V(validation_metrics)
    ME --> HM(hist_metrics)
    ME --> PM(ep_metrics)

```

## Clusters defined by generator

A possible tweak that could result in better clusters, or at least an easier process for allocating `ep_data` rows to clusters.

```mermaid

flowchart TD
    A{Waterfall} --> | ep_data | Clu{Clustering}
    Clu --> |clusters| F{Regression}
    A --> | data_by_subplant | F
    Clu --> |clusters| ME
    F --> |coef| ME
    A --> | data_by_subplant | ME{Metric Est}
    A --> |hist_data| ME
    A --> |ep_data| ME
    ME --> V(validation_metrics)
    ME --> HM(hist_metrics)
    ME --> PM(ep_metrics)

```

## Metric estimation

We define a function $h$ that takes in a dataframe from the python side of gencost (e.g. `data_by_subplant`, `hist_data`, or `ep_data`) and returns a dataframe containing only the adjusted columns that are used in the regression. We prepare the data for the regression as follows:

$$ \mathbf{G} = h(\texttt{data\\_by\\_subplant}); \qquad \mathbf{d} = \texttt{data\\_by\\_subplant}[\texttt{real\\_opex}] $$


We can then calculate the model parameters or coefficients $\mathbf{m}$ using the left inverse of $\mathbf{G}$:

$$ \mathbf{m} = (\mathbf{G}^T \mathbf{G})^{-1} \mathbf{G}^T \mathbf{d}$$

Because our goal is to break the dependent variable into cost components, we don't want to calculate the fitted values but rather a sort of decomposed fitted value $\mathbf{F}$:

$$\mathbf{F} = \mathbf{G} \times diag(\mathbf{m})$$

Next we define an $n\times 3$ matrix $\mathbf{L}$ which we use to sum the $n$ columns of $\mathbf{F}$ into 3 columns, one for each of the kinds of costs we are interested in, i.e. fixed, variable, and start.

$$\mathbf{F}' = \mathbf{F} \mathbf{L}$$


$$\mathbf{F}' = \left[ \sum_\mathbf{f} \mathbf{f}_j \quad \sum_v \mathbf{f}_j \quad   \sum_s \mathbf{f}_j \right] $$


To calculate the final generator-level metrics of FOM, VOM, and SOM, we then divide $\mathbf{F}'$ element-wise by $\mathbf{Q}$ which has $m$ rows and 3 columns, the first being capacity, the second generation, and the third starts times capacity.



