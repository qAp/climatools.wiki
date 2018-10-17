# lblnew

## What is lblnew?
lblnew refers to code that runs the usual line-by-line calculation while also the new k-distribution calculation; the code for these two types of calculations are interwoven.  The main reason for this is to be able to quickly and reliably develop and test the new k-distribution model, and once satisfactory, break it up into line-by-line and k-distribution parts, where the latter would go into the new CLIRAD. Therefore, with each execution, an lblnew code produces more than one set of results: one from the usual line-by-line calculation, and one or more from k-distribution calculations.  

# lblnew-bestfit
lblnew-bestfit is the version of lblnew that only runs for a single (gas, spectral band) pair at a time.  For example, it can be run for H2O in spectral band 1, but not for H2O in spectral band 1 to 2.  To run lblnew-bestfit, hyperparameters of the new k-distribution method, such as ng_refs, wgt, etc., are set as input.  

By comparing the line-by-line and k-distribution results after each run, the hyperparameters are adjusted accordingly, until a set of hyperparameter values is obtained that we subjectively judge to produce k-distribution results that match most closely to the line-by-line results.  This set is the "best-fit" hyperparameter set.

The results produced by lblnew-bestfit are the fluxes and cooling rates at each atmosphere level/layer, in each g-interval of that particular pair of gas and spectral band, and for the k-distribution results, at each diffusivity.

## How to run lblnew-bestfit?  
lblnew-bestfit is written in Fortran.  After obtaining the source code, the input parameter values can be edited in the main program, then it can be compiled and run.  Alternatively, climatools can be used to define and pass input parameter values to run lblnew-bestfit.



#### Setting up climatools to run lblnew-bestfit  
In order to use climatools to run lblnew-bestfit, it first needs to know where the source code for lblnew-bestfit is and where you intend to run lblnew-bestfit and save its output files:

#### Running lblnew-bestfit with climatools


You might find the workflow in the [run_lblnew-bestfit.ipynb] notebook useful.


# lblnew-overlap
lblnew-overlap is the version of lblnew that runs for one or more gases within a single spectral band.  For example, it can be run for H2O+CO2 in band 3, but not for H2O+CO2 from band 3 to band 5.  The hyperparameters of the new k-distribution model are not set as input, but as internal parameters in the code.  We normally use the bestfit sets obtained from the lblnew-bestfit runs for these.  

The results produced by lblnew-overlap are the fluxes and cooling rates at each atmosphere level/layer, at each diffusivity (for the k-distribution results).

## How to run lblnew-overlap?  


#### Setting up climatools to run lblnew-overlap  

#### Running lblnew-overlap with climatools

You might find it useful to use the workflow in the [run_lblnew-overlap.ipynb] notebook.






[run_lblnew-bestfit.ipynb]:../tree/develop/climatools/notebooks/run_lblnew-bestfit.ipynb
[run_lblnew-overlap.ipynb]:../tree/develop/climatools/notebooks/run_lblnew-overlap.ipynb