# Gas-Pressure-Constrained Distribution System Restoration With Gas-Side Cold Load Pickup

Supplementary material for the manuscript of the same title, submitted to *IEEE Transactions on Power Systems*.

H. Wang, Z. Wu, S. Yao, W. Gu, and Y. Liu

## Contents

- [supplement.pdf](supplement.pdf): symbols beyond the manuscript's nomenclature and furnace-population details of the gas-side cold load pickup kernel (Appendix A); electric calibration (Appendix B); pipe pressure-drop relation and chord tabulation (Appendix C); details of the staging rules, gas-side interfaces, rescheduling variants, and diagnostics (Appendix D); supplementary results, including solver status with a cross-check against HiGHS, and minute-level simulation (Appendix E).

Equation numbers without a letter refer to the manuscript.

## Data

The [data guide](data/README.md) maps each figure and table to the underlying data and explains the columns, units and case selections.

- [Test systems](data/test_systems/) include the feeders, gas networks, home allocations and derived 15-minute heating kernels.
- [Figure and table data](data/figures/) give the plotted values and reported checks.
- [Case results](data/results/cases.csv) include the restoration steps, pressure minima and unserved energy. [Additional results](data/results/) cover model verification, robustness and the simpler IEEE 33 formulation.

The model and simulation code will be released after acceptance.

## Licence

The supplementary material and the data in this repository are licensed under the [Creative Commons Attribution 4.0 International licence](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); see [LICENSE](LICENSE). Please cite the manuscript when using them. The feeder data derived from MATPOWER and OpenDSS keep their own notices in [data/test_systems](data/test_systems/).
