# Modelling part of Manoim-Wolkowitz, Tunc et al. 2026

This repository includes the code for the mushroom body model used for investigating the role of lateral Kenyon cell - Kenyon cell interactions in mediating efficiency and specificity of learning.
Published paper can be found under: https://doi.org/10.1016/j.cub.2026.01.014

## Repository structure

Folder "codes" contains all the scripts, and folder "data" contains calcium imaging data from Manoim et al. 2022 (https://doi.org/10.1016/j.cub.2022.09.007), which is required for fitting model parameters. 
Running the scripts generates further figures used in the manuscript, as well as data files for model simulations, which are not part of this repository. requirements.txt shows the required packages to run the scripts.

Some scripts need to be executed before others:

* **fit_rate_model_to_data.py:** This script is required to be executed BEFORE any other script, as it saves the model parameters fitted to calcium imaging data. Other scripts cannot work without running this script before.
* **rate_model_get_summed_KC_activity_different_model_variants.py:** This script needs to be run before any script that is needed for learning simulations (i.e. learning_rate_screening_mbon_normalized.py AND plot_valences_normalized_mbon), since it saves the parameters required for tuning the MBON output.
* plot_valences_normalized_mbon needs.py to be run AFTER running learning_rate_screening_mbon_normalized.py, since it depends on the data saved in the latter script.
* plot correlation_different_overlaps.py needs to be run AFTER running inter_odor_activity_correlation_sparseness.py, since it depends on the data saved in the latter script.
* **Function scripts:**
  * fit_functions.py contains all the functions required for fitting model parameters to calcium imaging data.
  * KC_population_calcium_rate_model_functions.py contains all the functions required for setting up  and simulating the model.
  * plotting_related_functions.py is imported in scripts to make figure layouts more aesthetic.

## Reproducing the figures

* **fit_rate_model_to_data.py:** Figures 2 B and S1 F,G
* **plot_valences_normalized_mbon.py:** Figures 2 C and S1 E
* **plot_correlation_different_overlaps.py:** Figure S1 A
* **inter_odor_activity_correlation_sparseness.py:** Figure S1 B-D
* **learning_rate_screening_mbon_normalized.py:** Figure S1 H
* **rate_model_odor_stimulation_activity_histograms.py** Figure S3 E

## Note on the lateral inhibition gate (added 2026-12-09)

In the lobe of the WT and OE models, the activity-dependent sigmoid multiplies the lateral inhibition variable at every Euler step (Eq. 3 in Methods S1; in the code `inh[i + 1] = inhibition_dynamics(...) * activity_dependent_inhibition_modulation_sigmoidal(...)`).
Because this multiplication is applied once per time step and is not scaled by the step size dt, the inhibition reached at steady
state depends on dt. For constant activity, the effective gate is a sigmoid with the same slope as the reported one, but with its inflection point shifted to:

    infp_eff = infp - slf * ln(tauinh / dt)

With the fitted parameters (infp = 1.282, slf = 0.168, tauinh = 1.005):

* model fit (`fit_rate_model_to_data.py`, dt = 1/30 s, the sampling of the imaging data): infp_eff = 0.71
* simulations (all other scripts, dt = 0.01 s): infp_eff = 0.51

The reported inflection point and the sigmoid plotted in Figure S1 F therefore describe the per-step factor, not the effective gate, and the simulations gate the inhibition at a somewhat lower activity than the fitted model.

The default branch `master` contains the code as published. The branch `inhibition_corrected` contains the corrected simulations;
the file `LI_gate_correction.txt` on that branch gives the derivation and the details for the effective gate.

**Effect on the published results.** 
We reran `rate_model_get_summed_KC_activity_different_model_variants.py`,
`learning_rate_screening_mbon_normalized.py` and `inter_odor_activity_correlation_sparseness.py` with the inflection point set so
that the simulations use the effective gate of the fit (`infp + slf * ln(dt_fit / dt)`, with the fit time step dt_fit = 1/30 s and the simulation time step dt = 0.01 s), with the same seeds and instances as the published scripts:

* KD and VI do not contain the gate and are unchanged.
* WT and OE become slightly sparser (CS+ sparseness +0.011 to +0.012), slightly less correlated (e.g. WT 0.046 -> 0.040 at 30 %
  overlap) and discriminate about equally or slightly better (final V(CS+) - V(CS-) changes by -0.002 to +0.011 across learning rates).
* The ranking of the model variants and all qualitative conclusions are unchanged.
* `rate_model_odor_stimulation_activity_histograms.py` (Figure S3 E) was not rerun.

**Reusing the model.** The published figures were made with the code on `master` (reported parameters at dt = 0.01 s). To simulate the model with the fitted parameters, i.e. effective inflection point of 0.71, use the branch `inhibition_corrected`. There, every simulation script
defines the time step of the fit and shifts the inflection point after the simulation time step dt is defined:

    sf_fit = 30  # sampling frequency (Hz) of the imaging data the model was fitted to (sf in fit_rate_model_to_data.py)
    dt_fit = 1 / sf_fit  # time step of the fit
    infp = infp + slf * np.log(dt_fit / dt)  # effective gate of the fit at the simulation dt

For dt = 0.01 s this gives infp = 1.484 instead of 1.282. The same lines keep the effective gate of the fit for any other dt.

### contact: itunc@uni-koeln.de, ibrahimalperentunc@protonmail.com
