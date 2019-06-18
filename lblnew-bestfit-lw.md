# lblnew-bestfit-lw
*lblnew-bestfit-lw* is an atmosphere radiation model that computes long-wave radiation for only a single spectral band and absorber.  With each execution, it carries out both a *line-by-line* calculation and a *k-dist* calculation.  The k-dist parameterization method is the one developed by Prof. Ming-Dah Chou et al. in around 2018. 

The line-by-line and k-dist results can be compared with each other.  The k-dist  results are affected by the values of a set of hyperparameters specific to the 
 parameterization method.  By iterating through sets of hyperparameter values that give progressively better matches with the line-by-line results, we arrive at a *bestfit* set.  

*lblnew-bestfit-lw* provides an optional calculation with each execution that computes the absorption coefficients at a set of pressures and temperatures.  The result is a table of absorption coefficients that can be imported into *cliradnew-lw* to be used for k-dist calculation.

## How to run
In the notebook [notebooks/run_lblnew-bestfit.ipynb](https://github.com/qAp/climatools/blob/develop/climatools/notebooks/run_lblnew-bestfit.ipynb) is shown a typical workflow when running **lblnew-bestfit-lw**.  In fact, you can simply change the input parameter values as desired in this notebook, and then you can:

1. Run **lblnew-bestfit-lw**.
2. Save the output to MongoDB.
2. Run the analysis that summarises the output fluxes and cooling rates in (another) notebook.



 