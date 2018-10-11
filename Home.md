# VBMC: Frequently Asked Questions

This FAQ is curated by [Luigi Acerbi](http://luigiacerbi.com/), and in constant expansion.
If you have questions not covered here, please feel free to ask me at luigi.acerbi@gmail.com (putting 'VBMC' in the subject of the email).


## Table of contents

- [General](#general)
  - [Which kind of problems is VBMC suited for?](#which-kind-of-problems-is-vbmc-suited-for)
  - [What do I do if VBMC is not suited for my problem?](#what-do-i-do-if-vbmc-is-not-suited-for-my-problem)
- [Installation](#installation)
  - [Where can I download VBMC?](#where-can-i-download-vbmc)
  - [Which MATLAB toolboxes or external packages does VBMC require?](#which-matlab-toolboxes-or-external-packages-does-vbmc-require)
  - [I am having trouble installing VBMC. Can you help?](#i-am-having-trouble-installing-vbmc-can-you-help)
- [Input arguments (target function: `fun`)](#input-arguments-target-function-fun)
  - [What is the target function?](#what-is-the-target-function)
  - [Wait, do I need a prior?](#wait-do-i-need-a-prior)
  - [How do I specify the prior to VBMC?](#how-do-i-specify-the-prior-to-vbmc)
  - [My target function requires additional data/inputs. How do I pass them to VBMC?](#my-target-function-requires-additional-datainputs-how-do-i-pass-them-to-vbmc)
  - [Does VBMC support inference with noisy (that is, stochastic) target functions?](#does-vbmc-support-inference-with-noisy-that-is-stochastic-target-functions)
- [Input arguments (domain: `x0`,`LB`,`UB`,`PLB`,`PUB`)](#input-arguments-domain-x0lbubplbpub)
  - [How do I choose the starting point `X0`?](#how-do-i-choose-the-starting-point-x0)
  - [How do I choose `LB` and `UB`?](#how-do-i-choose-lb-and-ub)
  - [Can I have parameters bounded only on one side?](#can-i-have-parameters-bounded-only-on-one-side)
  - [Can I set `LB = UB` for some variable to fix it to a given value?](#can-i-set-lb--ub-for-some-variable-to-fix-it-to-a-given-value)
  - [How do I choose `PLB` and `PUB`?](#how-do-i-choose-plb-and-pub)
  - [How do I prevent VBMC from evaluating certain inputs or regions of input space?](#how-do-i-prevent-vbmc-from-evaluating-certain-inputs-or-regions-of-input-space)
  - [Does VBMC support inference with integer parameters?](#does-vbmc-support-inference-with-integer-parameters)
- [Output arguments](#output-arguments)
  - [How is `FVAL` computed?](#how-is-fval-computed)
  - [Why do you estimate `FVAL` by averaging additional function evaluations? Can't you return the Gaussian process prediction at `X`?](#why-do-you-estimate-fval-by-averaging-additional-function-evaluations-cant-you-return-the-gaussian-process-prediction-at-x)
  - [How is `overhead` in `OUTPUT` defined?](#how-is-overhead-in-output-defined)
  - [What's in the undocumented outputs of BADS?](#whats-in-the-undocumented-outputs-of-bads)
- [Display](#display)
  - [What are the quantities displayed by BADS during optimization?](#what-are-the-quantities-displayed-by-bads-during-optimization)
  - [Sometimes as `Actions` during optimization I read `Train (fail)`. What does it mean?](#sometimes-as-actions-during-optimization-i-read-train-fail-what-does-it-mean)
- [Troubleshooting](#troubleshooting)
  - [BADS crashes saying that `The returned function value must be a finite real-valued scalar`. What do I do?](#bads-crashes-saying-that-the-returned-function-value-must-be-a-finite-real-valued-scalar-what-do-i-do)
  - [During optimization I received a warning that `The mesh attempted to expand above maximum size too many times`. What does it mean?](#during-optimization-i-received-a-warning-that-the-mesh-attempted-to-expand-above-maximum-size-too-many-times-what-does-it-mean)
  - [I am passing a `NONBCON` function handle to BADS, but I get an error that `NONBCON should be a function handle that takes a matrix X as input and returns a column vector of bound violations`. What am I doing wrong?](#i-am-passing-a-nonbcon-function-handle-to-bads-but-i-get-an-error-that-nonbcon-should-be-a-function-handle-that-takes-a-matrix-x-as-input-and-returns-a-column-vector-of-bound-violations-what-am-i-doing-wrong)
  - [I have been running BADS with a deterministic objective function from the same starting point, but I get different results each time. Is something wrong?](#i-have-been-running-bads-with-a-deterministic-objective-function-from-the-same-starting-point-but-i-get-different-results-each-time-is-something-wrong)
- [Miscellanea](#miscellanea)
  - [This is interesting, but shouldn't we ideally compute full posterior distributions?](#this-is-interesting-but-shouldnt-we-ideally-compute-full-posterior-distributions)
  - [Are you planning to port BADS to other languages?](#are-you-planning-to-port-bads-to-other-languages)

## General

- #### Which kind of problems is VBMC suited for?

  I would recommend VBMC for problems in which:
  - the target likelihood function is at least moderately expensive to compute (about 0.5 s or more per function evaluation);
  - the gradient is unavailable;
  - the number of input parameters is up to about `D = 10` (*maybe* up to `20`, but not more);
  - the target posterior is continuous and reasonably smooth, such that it can be approximated by a Gaussian process (GP) with a smooth kernel. This is generally difficult to know *a priori*, but you can look for [telltale signs](...) that the VBMC approximation is failing. 

  If your likelihood function is fully analytical — or, more generally, fast to evaluate —, VBMC is most likely not the best tool for your problem (see [below](#what-do-i-do-if-vbmc-is-not-suited-for-my-problem)).

- #### What do I do if VBMC is not suited for my problem?

  If the likelihood function is smooth and analytical (and fast to compute), you should consider estimating the posterior via Markov Chain Monte Carlo, for example using probabilistic programming languages such as [Stan](http://mc-stan.org/) or [PyMC3](https://docs.pymc.io/).

  If the likelihood function is computationally expensive *and* non-smooth (or it produces a pathological posterior), then, well, tough luck. In this case, you may see if revising your model, for example by changing the parameterization, produces a posterior landscape which is more compatible with the approximations used by VBMC.

  Alternatively, you may give up on full (approximate) Bayesian inference, and resort instead to maximum-likelihood (or maximum-a-posteriori) estimation, using an efficient optimization algorithm such as [Bayesian Adaptive Direct Search (BADS)](https://github.com/lacerbi/bads).


## Installation

- #### Where can I download VBMC?

  [Here](https://github.com/lacerbi/vbmc/archive/master.zip).

- #### Which MATLAB toolboxes or external packages does VBMC require?

  At the moment, VBMC requires MATLAB's [Optimization Toolbox](https://www.mathworks.com/products/optimization.html)™ and possibly the [Statistics and Machine Learning Toolbox](https://www.mathworks.com/products/statistics.html)™. If I receive enough requests, I might remove dependency from these toolboxes in future versions of VBMC.

- #### I am having trouble installing VBMC. Can you help?

  Sure. The VBMC installation  should be pretty straightforward, so write me in detail which problem you are having.

## Input arguments (target function: `fun`)

- #### What is the target function?

  The target function in VBMC is the (unnormalized) log posterior or log joint probability density, usually specified via a function handle `fun`, the first input argument to `vbmc`.

  For a typical model-fitting problem, `fun` is a function that computes the (unnormalized) log posterior of an input parameter vector `x`, for a given dataset and model. The log posterior is computed as log likelihood plus log prior.

- #### Wait, do I need a prior?

  Yes, you do. For the marginal likelihood (model evidence) to make sense as a model comparison metric, you should use a *proper* prior over the parameters (that is, a prior that integrates to 1). Horrible things happen if you compute the marginal likelihood with an improper or unnormalized prior. Since VBMC computes the ELBO, a lower bound to the (log) marginal likelihood, you need a prior.

  Also, a prior will come in handy to set plausible bounds for the parameters (see [below](#how-do-i-choose-plb-and-pub)).

  A uniform bounded prior over parameters is okay (although not ideal), as long as you correctly normalize it.

- #### How do I specify the prior to VBMC?

  At the moment, VBMC does not have explicit knowledge of the prior. 
  You pass to VBMC the target function `fun`, which is a black-box handle to the log joint distribution, that is log likelihood plus log prior.

  For this reason, VBMC does *not* automatically normalize the prior — that is up to you.

- #### My target function requires additional data/inputs. How do I pass them to VBMC?

  Suppose that your function takes two inputs, `fun(x,data)`.

  The first solution consists of defining a new function handle
  ```matlab
  funwdata = @(x) fun(x,data);
  ```
  where `data` has been defined before in the code. Now you can pass to VBMC `funwdata`, which takes a single input. 
  Note that a *copy* of `data` is embedded in `funwdata`. If you subsequently make any change to the original `data`, you 
  will need to redefine the function handle if you want the changes to reflect in the inference.

  Alternatively, VBMC can take additional inputs after `OPTIONS` (the seventh argument). Any additional input is passed to the target function. In this case, you would write
  ```matlab
  X = vbmc(fun,X0,LB,UB,PLB,PUB,OPTIONS,data) 
  ```

- #### Does VBMC support inference with *noisy* (that is, *stochastic*) target functions?

  A target function is *noisy* (or *stochastic*) if it can return different results when evaluated twice at the same point `x`. Conversely, a non-noisy target function is *deterministic*. Log likelihoods can be noisy when evaluated through simulation (e.g., via Monte Carlo methods).

  Currently VBMC does *not* support noisy target functions as input.
  Constructing an inference algorithm which is robust under non-negligible amounts of noise is quite tricky, and venue for future work.


## Input arguments (domain: `x0`,`LB`,`UB`,`PLB`,`PUB`)

- #### How do I choose the starting point `X0`?

  First of all, keep in mind that you should run VBMC from different starting points, as a [sanity check](...) for your solutions.

  A good starting point belongs to regions of high posterior probability density (even better, to *typical* regions).
  Generally, a point in the vicinity of the mode of the posterior would represent a reasonable starting point (this is [not necessarily true in high dimension](https://www.inference.vc/high-dimensional-gaussian-distributions-are-soap-bubble/), but VBMC only operates in relatively low dimension).
  You can find such points by running a few iterations of an optimizer first. 

  Note that a starting point cannot be *on* the bounds `LB` or `UB`. You can avoid this issue by constraining the preliminary optimization to be inside the plausible box, that is within `PLB` and `PUB`  (see also [below](#how-do-i-choose-plb-and-pub)).

  For example, you can use [Bayesian Adaptive Direct Search (BADS)](https://github.com/lacerbi/bads) to perform the preliminary optimization inside the plausible box, as follows:
  ```matlab
  % Pick starting point via a preliminary optimization with BADS
  nvars = numel(PLB);
  X0 = PLB + rand(1,nvars) .* (PUB - PLB);
  opt_options = bads('defaults'); 
  opt_options.MaxFunEvals = 50*D;  % Quick optimization
  X0 = bads(@(x) -fun(x),X0,PLB,PUB,[],[],[],opt_options);
  ```

- #### How do I choose `LB` and `UB`?

  `LB` and `UB` are the *hard bounds* of the parameter space of the model of interest. These are *strict* inequalities, in that for any coordinate dimension `i`, `LB(i) < X(i) < UB(i)`. 

  You can set the hard bounds to the *support* of the posterior probability density (that is, the region with nonzero probability density). For each each coordinate dimension, the choice is between:

  - unconstrained coordinates, specified with `LB(i) = -Inf` and `UB(i) = Inf`; or
  - bounded coordinates, in which both `LB(i)` and `UB(i)` are finite (with `LB(i) < UB(i)`).


- #### Can I have parameters bounded only on one side?

  Half-bounded parameters are coordinate dimensions for which one bound is finite and the other is infinite. At the moment, VBMC does not support half-bounded parameters.

  If you need to set a half-bound constraint, fix the 'unbounded' half to some large but meaningful value (e.g., the 0.01th or 99.9th percentile of the prior, for, respectively, an 'unbounded' lower/upper bound). Do **not** set the unbounded half to some impossibly large value, with respect to the scale of your problem, otherwise VBMC is likely to fail.


- #### Can I set `LB = UB` for some variable to fix it to a given value?

  No — at the moment, `LB` and `UB` need to be distinct. This feature might be included in future versions of VBMC.

- #### How do I choose `PLB` and `PUB`?

  `PLB` and `PUB` are the *plausible* (or *reasonable*) bounds, which denote a region of high posterior probability mass.
  Plausible bounds are used by VBMC to draw training points to construct the starting approximation of the posterior, and to initialize various hyperparameters of the algorithm, such as typical scales for the parameters. 

  The plausible bounds need to be finite, and distinct from the hard bounds `LB` and `UB`.

  In the absence of other information, I would recommend to set the plausible range as the ~68% percentile interval of the prior (that is, set `PLB` to the 15.87% percentile and `PUB` to the 84.13% percentile).

  For example, for a Gaussian prior with a given mean `mu` and standard deviation `SD`, this would amount to
  ```matlab
  PLB = norminv(0.1587,mu,SD);
  PUB = norminv(0.8413,mu,SD);
  ```
  which is about equivalent to
  ```matlab
  PLB = mu - SD;
  PUB = mu + SD;
  ```
  Somewhat counter-intuitively, if in doubt about the location of a high posterior probability region, it is better to choose *narrower* plausible bounds than wide ones. The rationale is that the Gaussian process approximation built by VBMC might fail if the algorithm ends up sampling from a region with extremely low posterior probability, and this is more likely to happen if the plausible bounds are arbitrarily large.
  
- #### How do I prevent VBMC from evaluating certain inputs or regions of input space?

  If these regions can be identified by coordinate-wise ranges, use `LB` and `UB`. 
  Otherwise, use the [prior over parameters](#wait-do-i-need-a-prior) to *gradually* and continuously reduce the probability for those regions (but never to zero).

  Do **not** have `FUN(X)` return `Inf`, `NaN` or `0` for invalid inputs.
  VBMC would simply crash (see [this question](#vbmc-crashes-saying-that-the-returned-function-value-must-be-a-finite-real-valued-scalar-what-do-i-do)). 

  Absolutely do **NOT** have `FUN(X)` return an arbitrarily small number (such as `realmin`) to enforce VBMC to avoid certain regions.
  This strategy may seem innocent enough, but in fact it may cripple VBMC by making its model of the target function nonsensical.

- #### Does VBMC support inference with integer parameters?

  No, VBMC does not support integer parameters (that is, variables forced to be integers — or, more in general, constrained to discrete values).
  Be aware that simple workarounds might break down the VBMC approximation, in particular the assumption that the underlying target function (the log posterior) is continuous and reasonably smooth.

## Output arguments

- #### What is `vp` and what do I do with it?

  `vp` is a MATLAB structure that represents the variational posterior — an approximation of the true posterior — computed by the VBMC inference algorithm.

  You can query and manipulate the variational posterior with the following functions:
  - `vbmc_rnd`: generate random samples from the variational posterior;
  - `vbmc_pdf`: evaluate the probability density of the variational posterior at a given point;
  - `vbmc_moments`: compute mean and covariance matrix of the variational posterior;
  - `vbmc_mode`: compute the mode of the variational posterior (that is, the maximum-a-posteriori or MAP estimate);
  - `vbmc_kldiv`: compute Kullback-Leibler divergence between two variational posteriors.

  You can see several usage examples in the VBMC tutorial [here](https://github.com/lacerbi/vbmc/blob/master/vbmc_examples.m).

- #### What are `elbo` and `elbo_sd`?

  `elbo` is the variational Expected Lower BOund estimated by VBMC, that is an approximation of a lower bound on the log marginal likelihood (or log model evidence). Note that there are two levels of approximation: 
  - variational inference computes the ELBO, which is a lower bound on the log marginal likelihood;
  - VBMC estimates the ELBO using a GP surrogate of the true posterior and Bayesian quadrature.

  `elbo_sd` is the uncertainty (standard deviation) on the *second part* of the above approximation. In variational inference, there is no direct way to know how far the ELBO is from the true log marginal likelihood (which would be the error of the first part).

  You can use `elbo` as a metric for model selection, with `elbo_sd` providing one of several diagnostics of convergence. You should not trust solutions with a fairly large uncertainty (say, `elbo_sd >> 0.1`).

- #### How is `overhead` in `OUTPUT` defined?

  This field of `OUTPUT` contains the *fractional overhead*, defined as (*total running time* / *total function time* - 1). Typically, you would expect `overhead` to be of order 1 or smaller for normal runs of VBMC. If the overhead is *much* larger than 1 (e.g., 10 or more), your problem affords fast evaluations and it is possible that it would benefit from other algorithms than VBMC (see [above](https://github.com/lacerbi/vbmc/wiki#what-do-i-do-if-vbmc-is-not-suited-for-my-problem)).

  For VBMC test problems and examples, you will find that the reported overhead is astronomical, which is expected since for demonstration purposes we are using simple analytical functions which are extremely fast to evaluate.

- #### What's in the undocumented outputs of `vbmc`?

  `vbmc` currently has two undocumented outputs, `optimState` and `stats`. The former contains a large number of   fields related to the internal state of the VBMC algorithm, whereas the latter contains detailed information and statistics about each iteration. As of now, these structs are returned for development of the algorithm and debugging purposes, and no explicit support is provided. 
  Future versions of VBMC might change the interface or the internal structure of these outputs.


## Display

- #### What are the quantities displayed by BADS during optimization?

  If `OPTIONS.Display` is set to `iter`, BADS displays the traces of several optimization quantities:
    - the `iteration` number;
    - the number of objective function evaluations `f-count`; 
    - the value of `f(x)` at the *incumbent* (current point); 
    - the normalized `MeshScale` size (that is, the POLL size parameter normalized to the [*plausible box*](#how-do-i-choose-plb-and-pub));
    - the current optimization stage and method (POLL or SEARCH, search type, and whether the are successful);
    - additional actions (such as re-training the Gaussian process).

   If the objective function is [noisy](#noisy-objective-function), instead of `f(x)` BADS will report the expected value `E[f(x)]` and its standard deviation `SD[f(x)]` at the incumbent, both estimated via the current Gaussian process model.

- #### I noticed that the series of displayed `ELBO` values is *not* monotonically increasing. Shouldn't the ELBO keep increasing during the variational optimization?

  Well spotted, but nothing to worry about. BADS keeps updating the estimate of `E[f(x)]` at the incumbent, which means that occasionally this value will *increase* across iterations, and sometimes it will oscillate for a few iterations. Also, if the noise is large, the Gaussian process approximation might occasionally fail, leading to outlier estimates for `E[f(x)]` (which should then recover in the subsequent iterations). All of this is part of the normal functioning of BADS.

- #### Sometimes as `Actions` during optimization I read `Train (fail)`. What does it mean?

  It means that BADS was unable to refit the Gaussian process model to the current local training set, usually due to numerical issues. Occasional failures are not reason of concern, in particular at the beginning or towards the end of the optimization. However, if a large number of training attempts are systematically failing, it might mean that BADS is having trouble. Sometimes this can be fixed by changing the problem parameterization, or perhaps there are other issues with the model.

## Troubleshooting

- #### BADS crashes saying that `The returned function value must be a finite real-valued scalar`. What do I do?

  This error means that your objective function has returned `Inf`, `NaN`, or a complex number. You should check your code 
  and understand why it returned a non-finite or complex value.

  `Inf`s and `NaN`s often arise because there are outcomes in your dataset (e.g., responses in a trial) to which 
  the tested model assigns a probability of `0` (usually due to numerical truncation). `log(0)` yields `-Inf`, 
  which is then propagated. In these cases, we recommend to make the model more robust by forcing all outcomes (e.g., the 
  likelihood associated with each trial) to have a minimum non-null probability, such as `sqrt(eps)` or some other small 
  value. This should not be necessary if the model already includes a non-zero *lapse rate*.

  Complex numbers usually arise because you are taking either a `log` or a `sqrt` of a negative number (of a quantity that 
  should not be negative). You might be setting wrong bounds for your variables, or maybe there are indexing issues.

  Note that some MATLAB optimizers, such as `fmincon`, are robust to `Inf`s and `NaN`s and just keep going, avoiding the 
  problematic region. However, we believe this is dangerous as it might hide deeper issues with the model implementation.

- #### During optimization I received a warning that `The mesh attempted to expand above maximum size too many times`. What does it mean?

  It means that *probably* your `PLB` or `PUB` bounds are too narrow; try widening them.
  If these are already as wide as `LB` and `UB`, it might be that your hard bounds are too narrow.

  If you do not think that this is the case, you can disable this warning by setting `OPTIONS.MeshOverflowsWarning = Inf`.

- #### I am passing a `NONBCON` function handle to BADS, but I get an error that `NONBCON should be a function handle that takes a matrix X as input and returns a column vector of bound violations`. What am I doing wrong?

  Most likely, your `NONBCON` accepts only a *vector* input and returns a scalar, whereas you should be sure that it takes a *matrix* input, and returns a vector of constraint violations. 

  For example, suppose that your input variables need to be ordered, such that `X(1) <= X(2)` and `X(2) <= X(3)`. Then you 
  should set
  ```matlab
  NONBCON = @(X) X(:,1) > X(:,2) | X(:,2) > X(:,3);
  ```
  whereas `NONBCON = @(X) X(1) > X(2) | X(2) > X(3)` would yield an error.

- #### I have been running BADS with a *deterministic* objective function from the *same* starting point, but I get different results each time. Is something wrong?

  Nothing is wrong per se. BADS is a stochastic optimizer, so results may differ between different runs, even with the same initial condition `X0`. If the returned `FVAL` varies *substantially* across runs from the same starting point, it might be a sign that your function landscape is particularly difficult. If `FVAL` is similar across runs, but the returned optimum `X` varies substantially, it is a sign that your function has a plateau or ridge, with trade-offs between parameters.

  If you want to have reproducible results (and this advice applies beyond BADS), we recommend to fix MATLAB's random seed to some known quantity via `rng` (e.g., setting it to the run number).


## Miscellanea

- #### This is interesting, but shouldn't we ideally compute full posterior distributions?

  Yes, we should! However, given the typical class of model-fitting problems BADS is designed for (see [here](#which-kind-of-problems-is-bads-suited-for)), obtaining the full posterior can be a challenging task. Fitting models via maximum-likelihood is a feasible alternative (other approaches would instead fit an approximate posterior, e.g., via variational inference). Still, this is an open problem. We are currently working on an off-the-shelf Markov Monte Carlo Chain method for computing posteriors of *black-box* computational models. Stay tuned.

- #### Are you planning to port BADS to other languages?

  There is a plan to port BADS to Python, although there is no roadmap for that yet. It will depend on several factors, 
  primarily whether I can find someone to help me along the way. See also [here](https://github.com/lacerbi/bads#bads-for-other-programming-languages) for updates.
