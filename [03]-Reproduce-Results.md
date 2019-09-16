# Synthetic Simulation Analysis

You can follow [`anlaysis/synthetic_data_analysis.ipynb`](https://github.com/shamindras/bradley-terry-convexopt/blob/master/analysis/synthetic_data_analysis.ipynb) to reproduce our works in synthetic simulation analysis
to replicate Figure 1 and Figure 2 in section 6.2 of [our paper](https://github.com/shamindras/bradley-terry-convexopt/blob/master/report/bttv_20190915_cmsac.pdf).

Block `[22]` generates Figure 1 and block `[21]` generates Figure 2. 

### Generating Simulation Data

<details>
  <summary>Details</summary>
`python/gen_simulation_dat.py` provides a package for generating simulation data. In block `[3]`, we use functions `beta_gaussian_process` and `get_game_matrix_list` to generate toy example with `N` objects and `T` time points for a sanity check on time-varying Bradley-Terry model. `beta_gaussian_process` samples ground-true parameter `beta_gp` from a Gaussian process, and then `get_game_matrix_list` simulates `tn` comparisons between each pair of objects 

```python
beta_gp = beta_gaussian_process(N, T, mu_parameters=[0,1], cov_parameters=[alpha,r], 
                                mu_type='constant', cov_type='toeplitz')
game_matrix_list = get_game_matrix_list(N, T, tn, beta_gp)
```

### Analysis with Traditional Methods

We compare time-varying Bradley-Terry model to two traditional methods, win rates and separate Bradley-Terry models at different time points. 

In block `[7]`, we get win rates for the objects.

In block `[8]`, we use `pgd_l2_sq` with `l_penalty=0` to run separate Bradley-Terry models at different time points.

### Fitting simulation data with <img src="http://latex.codecogs.com/svg.latex?\ell_2^2" border="0" height="20"/>-penalty.

In block `[10]`, we use `cv_utils.loocv` to cross-validate on smoothness penalty parameter <img src="http://latex.codecogs.com/svg.latex?\lambda" border="0" height="15"/> and get a cross-validated estimate `beta_l2sq_cv`.

In block `[12]`, we get a plot of cross-validation loss versus <img src="http://latex.codecogs.com/svg.latex?\lambda" border="0" height="15"/>.

### Fitting simulation data with <img src="http://latex.codecogs.com/svg.latex?\ell_2/\ell_1" border="0" height="20"/>-penalty.

In block `[13]` and `[14]`, we fit our model with <img src="http://latex.codecogs.com/svg.latex?\ell_2 / \ell_1" border="0" height="20"/>-penalty by setting a specific value of <img src="http://latex.codecogs.com/svg.latex?\lambda" border="0" height="15"/>. One can uncomment the code in the two blocks to run LOOCV.
  
</details>

# Analysis on NFL data

You then can follow [`anlaysis/analysis_nfl.ipynb`](https://github.com/shamindras/bradley-terry-convexopt/blob/master/analysis/analysis_nfl.ipynb) to reproduce our works in synthetic simulation analysis
to replicate Table 1 in section 7 of [our paper](https://github.com/shamindras/bradley-terry-convexopt/blob/master/report/bttv_20190915_cmsac.pdf).

### Download the nflWAR data
We can download the **nflWAR data** by simply running

``` bash
make get_nfl_filt_data
```

