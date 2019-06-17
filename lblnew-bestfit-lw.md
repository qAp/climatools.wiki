# lblnew-bestfit-lw
This radiation model computes long-wave radiation for only a single spectral band and absorber.  It carries out both a line-by-line calculation and a parameterization calculation.  The k-distribution parameterization method is the one developed by Prof Ming-Dah Chou et al. in around 2018. 

This model has the following main functionalities:  
* It allows the line-by-line calculation for a single spectral band and absorber.
* It lets us adjust the k-distribution parameterization parameters until we find a set that produces results that best match the line-by-line results.  Hence the 'best-fit' in the name.
* Once we find a set that we think is best-fit, we can compute the absorption coefficient values based on this set at chosen pressures and temperatures, and then load these into **cliradnew-lw** for repeated use.  

## How to run
In the notebook [notebooks/run_lblnew-bestfit.ipynb](https://github.com/qAp/climatools/blob/develop/climatools/notebooks/run_lblnew-bestfit.ipynb) is shown a typical workflow when running **lblnew-bestfit-lw**.  In fact, you can simply change the input parameter values as desired in this notebook, and then you can:

1. Run **lblnew-bestfit-lw**.
2. Save the output to MongoDB.
2. Run the analysis that summarises the output fluxes and cooling rates in (another) notebook.



 