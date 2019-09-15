## Preprocessing data

Throughout this package, utils expect `data` as a `numpy.ndarray` with shape `(T, N, N)` where `T` and `N` denote the numbers of time points and compared objects, respectively. `data(t, i, j)` contains how many times object `i` out performed object `j` at time point `t`. 

## Fitting time-varying Bradley-Terry model

Fitting our model, we seek parameter <img src="http://latex.codecogs.com/svg.latex?\bm{\beta}" border="0" height="15"/> which best represents the given `data`. This formulates into the following optimization problem:

<p align="center">
  <img src="http://latex.codecogs.com/svg.latex?%5Cmin_%7B%5C%7B%5Cbm%7B%5Cbeta%7D%5E%7B%28t%29%7D%5C%7D_%7Bt%20%5Cin%20%5BT%5D%7D%7D%20%5Cunderbrace%7B-%5Csum_%7Bt%20%3D%201%7D%5E%7BT%7D%20%5Cell_t%28%5Cbm%7B%5Cbeta%7D%5E%7B%28t%29%7D%29%7D_%7B%5Ctext%7Bnegative%20log-likelihood%7D%7D%20&plus;%20%5Cunderbrace%7B%5Clambda%5Csum_%7Bt%20%3D%201%7D%5E%7BT-1%7D%20h%28%5Cbm%7B%5Cbeta%7D%5E%7B%28t%20&plus;%201%29%7D%20-%20%5Cbm%7B%5Cbeta%7D%5E%7B%28t%29%7D%29%7D_%7B%5Ctext%7Bconvex%20penalty%7D%7D%2C%20%5Ctext%7B%20s.t.%20%7D%20%5Csum_%7Bi%3D1%7D%5EN%5Cbeta%5E%7B%281%29%7D_%7Bi%7D%20%3D%200" border="0" height="80"/>
</p>

`python/opt_utils.py` provides a package of functions which are designed for this problem with <img src="http://latex.codecogs.com/svg.latex?\ell_2^2" border="0" height="15"/>, <img src="http://latex.codecogs.com/svg.latex?\ell_2" border="0" height="15"/>, and <img src="http://latex.codecogs.com/svg.latex?\ell_1" border="0" height="15"/>-penalty. A typical optimizing function looks like:

```python
opt_fn(data, l_penalty, beta_init=None, verbose=False, **kwargs)
```

* `data` is the above `(T, N, N)` shaped preprocessed data above. 
* `l_penalty` is a scalar value for <img src="http://latex.codecogs.com/svg.latex?\lambda" border="0" height="15"/> in our loss function. 
* We can also give a manual initial value for <img src="http://latex.codecogs.com/svg.latex?\bm{\beta}" border="0" height="15"/> through argument `beta_init`. Since time-varying Bradley-Terry model pertains uniqueness, under a weak condition, a manual initial value does not effect its output. However, nice initial values help with reducing computational costs.
* Setting `verbose = True`, we can let this function give verbal feedback. 
* For each function, there are specific arguments used in optimization processes such as `max_iter` (maximum number of iteration), `ths` (threshold for convergence), `step_size`, etc.

We can fit time-varying Bradley-Terry models with a choice of `l_penalty` in one line command:
```python
objective_rec, beta = opt_fn(data, l_penalty)
```
* `objective_rec` is a trace back of the objective function during optimization process.
* `beta` is the desired solution for the problem above. It is in `(T, N)`-shaped `numpy.ndarray`.

In following subsections, we list optimizing functions for each of <img src="http://latex.codecogs.com/svg.latex?\ell_2^2" border="0" height="15"/>, <img src="http://latex.codecogs.com/svg.latex?\ell_2" border="0" height="15"/>, and <img src="http://latex.codecogs.com/svg.latex?\ell_1" border="0" height="15"/>-penalty terms.

### <img src="http://latex.codecogs.com/svg.latex?\ell_2^2" border="0" height="20"/>-penalty

We implemented proximal gradient descent(PGD) or Newton's method for time-varying Bradley-Terry model with <img src="http://latex.codecogs.com/svg.latex?\ell_2^2" border="0" height="15"/>-penalty:

```python
pgd_l2_sq(data, l_penalty, beta_init=None, verbose=False,
          max_iter=1000, ths=1e-12, step_init=0.5, max_back=200, a=0.2, b=0.5)

newton_l2_sq(data, l_penalty=1, beta_init=None, verbose=False,
             max_iter=1000, ths=1e-12, step_init=1, max_back=200, a=0.01, b=0.3)
```

Both functions take additional keyword arguments used in backtracking line search: `max_back`, `a`, and `b`. (See Section 8.2.1 in appendices of our paper or other optimization literature for backtracking line search.) If you do not want to use this feature, you can simply set `max_back = 0` and set `step_init` to be your choice of step size.

In our paper, `newton_l2_sq` was mostly used for its superiority in computational efficiency. We only used `pgd_l2_sq` in getting vanilla Bradley-Terry results.

### <img src="http://latex.codecogs.com/svg.latex?\ell_2" border="0" height="20"/> or <img src="http://latex.codecogs.com/svg.latex?\ell_1" border="0" height="20"/>-penalty

We implemented gradient descent(GD) or alternating direction method of multipliers(ADMM) for time-varying Bradley-Terry model with <img src="http://latex.codecogs.com/svg.latex?\ell_2" border="0" height="15"/> or <img src="http://latex.codecogs.com/svg.latex?\ell_1" border="0" height="15"/>-penalty:

``` python
gd_l2(data, l_penalty, beta_init=None, verbose=False,
      max_iter=1000, ths=1e-12, step_init=1, max_back=200, a=0.01, b=0.3)

gd_l1(data, l_penalty, beta_init=None, verbose=False
      max_iter=50000, ths=1e-12, step_size=0.05)
```
`gd_l2` features backtracking line search and takes inputs `max_back`, `a`, and `b`. On the other hand, `gd_l1` is implemented only with vanilla gradient descent because of <img src="http://latex.codecogs.com/svg.latex?\ell_1" border="0" height="15"/>-penalty's shape.

```python
admm_l2(data, l_penalty, beta_init=None, verbose=False, 
        max_iter=1000, ths=1e-12, eta=20, step_init=1, max_back=200, a=0.01, b=0.3, return_b_obj=False)

admm_l1(data, l_penalty, beta_init=None, verbose=False, 
        max_iter=1000, ths=1e-12, eta=20, step_init=1, max_back=200, a=0.01, b=0.3, return_b_obj=False)
```

`admm_l2` and `admm_l1` takes two additional keyword arguments `eta` and `return_b_obj`.
* `eta` takes a value for <img src="http://latex.codecogs.com/svg.latex?\eta" border="0" height="15"/> used in updates in ADMM scheme. (See Section 4.2 in our paper and other optimization literatures for <img src="http://latex.codecogs.com/svg.latex?\eta" border="0" height="15"/>'s role in ADMM.)
* If `return_b_obj = True`, these functions also outputs a traceback for objective functions in updates of <img src="http://latex.codecogs.com/svg.latex?\bm{\beta}" border="0" height="15"/>:
```python
objective_rec, objective_b_l2, beta = admm_lx(dtaa, l_penalty, return_b_obj=True)
```

## Leave-one-out Cross-validation (LOOCV)

To impose a smoothness constraint on parameter <img src="http://latex.codecogs.com/svg.latex?\bm{\beta}" border="0" height="15"/>, we should give a choice of smoothness penalty parameter <img src="http://latex.codecogs.com/svg.latex?\lambda" border="0" height="15"/>. You can give this based on domain knowledge and heuristics. (You can refer Section 5.1 in our paper for a suggested heuristic.) On the other hand, we recommend a data-driven approach, LOOCV which performs provably successful prediction and generates reproducible analyses.

`python/cv_utils.py` provides a concise interface on performing stochastic LOOCV for a data-driven choice of <img src="http://latex.codecogs.com/svg.latex?\lambda" border="0" height="15"/>. Using `loocv` function, you can obtain cross-validated <img src="http://latex.codecogs.com/svg.latex?\lambda" border="0" height="15"/> and the corresponding estimate with any choice of penalty terms and optimizing functions in one line command:

```python
lambda_cv, nll_lambdas, beta_cv = loocv(data, lambdas_smooth, opt_fn)
```
* `lambda_cv` is our chosen <img src="http://latex.codecogs.com/svg.latex?\lambda" border="0" height="15"/>.
* `nll_lambdas` is a 1-dimensional array of losses in predictive performances <img src="http://latex.codecogs.com/svg.latex?\hat{nll}_\lambda" border="0" height="15"/> of candidate <img src="http://latex.codecogs.com/svg.latex?\lambda" border="0" height="15"/>'s given as `lambdas_smooth`.
* `beta_cv` is our cross-validated estimate

`loocv` is designed for stochastic LOOCV in general setting of time-varying Bradley-Terry model fitting. If `opt_fn` is given to take `data` and `l_penalty` to fit the model, `loocv` chooses cross-validated <img src="http://latex.codecogs.com/svg.latex?\lambda" border="0" height="15"/> no matter which penalty function `opt_fn` optimizes with. (Even if it is not among <img src="http://latex.codecogs.com/svg.latex?\ell_2^2" border="0" height="15"/>, <img src="http://latex.codecogs.com/svg.latex?\ell_2" border="0" height="15"/>, and <img src="http://latex.codecogs.com/svg.latex?\ell_1" border="0" height="15"/>)

`loocv` takes additional keyword arguments:
* `num_loocv`: the number of randomly sampled held-out comparison
* `get_estimate`: If `True`, the estimate for each candidate <img src="http://latex.codecogs.com/svg.latex?\lambda" border="0" height="15"/> is found and used as an initial value for the following LOOCV procedures.
* `**kwargs`: reserved for keyword arguments in `opt_fn`
