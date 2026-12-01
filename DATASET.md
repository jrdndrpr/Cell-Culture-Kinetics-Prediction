# Dataset Description and Provenance

## Dataset included in this repository

The project uses `datasets/dataset_cell_growth_7factor.csv`, a tabular simulated cell-culture dataset containing 25,600 observations. Each row contains seven process-condition inputs and three kinetic response variables.

**Inputs**

- Temperature (°C)
- pH
- Glucose concentration (mM)
- Glutamine concentration (mM)
- Lactate concentration (mM)
- Ammonia concentration (mM)
- Viable cell density (cells/mL)

**Targets**

- Specific growth rate (d⁻¹)
- Specific death rate (d⁻¹)
- Specific recombinant-protein production rate (pg cell⁻¹ d⁻¹)

## Provenance status

The repository currently identifies this dataset as simulated, but the accompanying project files do not identify its original author, publication, code generator, governing equations, parameter distributions, or simulation assumptions. Those details are therefore **not asserted here**. Before treating the dataset as a scientifically traceable benchmark, add the original source or document the generation procedure and its assumptions.

The CSV is retained as the project input. The analysis should be interpreted as a comparison of modelling methods on this supplied simulated dataset, not as evidence of predictive performance on experimental or industrial bioreactor data.

## Reuse and licensing

No separate dataset licence or redistribution permission is documented in the repository. Do not assume that the dataset is covered by a software licence added to the project. Confirm the dataset's source and permitted use before redistributing it or assigning it a licence.
