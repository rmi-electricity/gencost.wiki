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

We define a function $h$ that takes in a dataframe from the python side of gencost (e.g. `data_by_subplant`, `hist_data`, or `ep_data`) and returns a dataframe containing only the adjusted columns that are the independent variables used in the regression. We prepare the data for the regression as follows:

$$ \mathbf{G} = h(\texttt{data\\_by\\_subplant}); \qquad \mathbf{d} = \texttt{data\\_by\\_subplant}[\texttt{real\\_opex}] $$

We can then calculate the model parameters or coefficients $\mathbf{m}$ using the left inverse of $\mathbf{G}$:

$$ \mathbf{m} = (\mathbf{G}^T \mathbf{G})^{-1} \mathbf{G}^T \mathbf{d}$$

Because our goal is to break the dependent variable into cost components, we don't want to calculate the fitted values but rather a sort of decomposed fitted value $\mathbf{D}$:

$$\mathbf{D} = \mathbf{G} \times diag(\mathbf{m})$$

Next we define an $n\times 3$ matrix $\mathbf{L}$ which we use to sum the $n$ columns of $\mathbf{F}$ into 3 columns, one for each of the kinds of costs we are interested in, i.e. fixed, variable, and start.

$$\mathbf{D}' = \mathbf{D} \mathbf{L}$$


$$\mathbf{D}' = \left[ \sum_f \mathbf{d}_j \quad \sum_v \mathbf{d}_j \quad   \sum_s \mathbf{d}_j \right] $$


f = fixed = {capacity_adj, gas_fixed_adj, oil_fixed_adj, CHP_fixed_adj, pollution_fixed_adj, pulverized_coal_fixed_adj, duct_burners_fixed_adj, supercritical_fixed_adj, age_fixed_adj, oil_age_fixed_adj, gas_pollution_fixed_adj}

v = variable = {gen_adj, oil_variable_adj, pollution_variable_adj, age_variable_adj, fluidized_bed_variable_adj, CHP_variable_adj, supercritical_variable_adj, gas_age_variable_adj, duct_burners_variable_adj, oil_age_variable_adj}

s = starts = {starts_adj, gas_starts_adj, oil_starts_adj}


To calculate the final generator-level metrics of FOM, VOM, and SOM, we then divide $\mathbf{F}'$ element-wise by $\mathbf{Q}$ which has $m$ rows and 3 columns, the first being capacity, the second generation, and the third starts times capacity.

If we put this into a mashup of python and R pseudocode it would look something like this:

```python

fixed_cols = [
    "capacity_adj",
    "gas_fixed_adj",
    "oil_fixed_adj",
    "CHP_fixed_adj",
    "pollution_fixed_adj",
    "pulverized_coal_fixed_adj",
    "duct_burners_fixed_adj",
    "supercritical_fixed_adj",
    "age_fixed_adj",
    "oil_age_fixed_adj",
    "gas_pollution_fixed_adj",
]

variable_cols = [
    "gen_adj",
    "oil_variable_adj",
    "pollution_variable_adj",
    "age_variable_adj",
    "fluidized_bed_variable_adj",
    "CHP_variable_adj",
    "supercritical_variable_adj",
    "gas_age_variable_adj",
    "duct_burners_variable_adj",
    "oil_age_variable_adj",
]

start_cols = ["starts_adj", "gas_starts_adj", "oil_starts_adj"]


def h(data):
    # here we make all the adjusted columns that are the independent
    # variables (from Patio Model Fossil Cost Analysis.R:1432:1553)
    pass


def calc_metrics(input_data, coefficients):
    # calculate independent variable values from any input data and select only those
    # particular adjusted values that have regression coefficients
    ind_var_values = h(input_data).select(coefficients.columns)

    # element-wise multiplication of independent variable values with coefficients
    decomposed_fitted = ind_var_values * coefficients

    # real_fixed_opex_per_kW_no_starts_est
    fom = sum(decomposed_fitted.select(fixed_cols), axis="columns") / (
        input_data.select("capacity_mw") * 1000
    )
    # real_variable_opex_per_MWh_est
    vom = sum(decomposed_fitted.select(variable_cols), axis="columns") / (
        input_data.select("gross_generation_mwh")
    )
    # real_opex_per_kW_start
    som = sum(decomposed_fitted.select(fixed_cols), axis="columns") / (
        input_data.select("capacity_mw") * input_data.select("generator_starts") * 1000
    )
    return fom, vom, som


# add the additional adjusted columns that are the independent variables
augmented = h(data_by_suplant)

# make sure we are using all the independent variables in all the right places
# this is a stand-in for where this should reall happen
assert sorted(ind_vars) == sorted(fixed_cols + variable_cols + start_cols)

# run the regression, much more happens here like clustering though
model = lm(dep_var ~ ind_vars, data=augmented)

# Calculate the three types of metrics
for_validation = calc_metrics(data_by_subplant, model.coefficients)

assert sum(for_validation, axis="columns") == model.fitted_dependent_variable

historical = calc_metrics(hist_data, model.coefficients)
eternal_present = calc_metrics(ep_data, model.coefficients)


```