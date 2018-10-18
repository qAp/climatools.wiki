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

1. Suppose your lblnew-bestfit source code is in the `~/lblnew-bestfit` directory, then you need to edit the file [climatools/climatools/lblnew/setup_bestfit.py] such that `DIR_SRC = '~/lblnew-bestfit/'`.

2. If you choose `'~/lblnew_runs'` to be the directory under which to make lblnew-bestfit runs and save their output files, then you need to edit the file [climatools/climatools/lblnew/pipeline.py] such that, inside the function `get_dir_case`, `dir_case` is set to
   ```
   dir_case = os.path.join(
     '~/lblnew_runs',                                                  
     setup.get_dir_from_param(param)) 
   ```
   This will be the directory under which a sub-directory will be automatically created for each clirad-lw run, whose path will indicate the input parameter values of the run.


#### Running lblnew-bestfit with climatools  
Once climatools has been set up, you can use it to run lblnew-bestfit.
1. First, import the following modules:  
```
import climatools.lblnew.setup_bestfit as setup_bestfit
import climatools.lblnew.pipeline as pipeline
```

2. Specify the input parameter values for your runs, in the form of list of 
 dictionaries. For example:
   ```
   params = [{'commitnumber': 'a22ab94',
             'band': '7',
             'molecule': 'n2o', 'conc': 3.2e-7,
             'vmin': 1215, 'vmax': 1380, 'dv': .05, 'nv': 20,
             'ref_pts': [(50, 250)],
             'ng_refs': [5],
             'ng_adju': [0],
             'klin': 2.22e-20,
             'option_wgt_k': 1,
             'wgt': [(.6, .7, .7, .8, 1)],
             'w_diffuse': [(1.66, 1.66, 1.66, 1.66, 1.66)],
             'option_wgt_flux': 1,
             'atmpro': 'mls', 'tsfc': 294,
             'option_compute_btable': 0,
             'option_compute_ktable': 0}]
   ```
   Each dictionary in the list represents a run.  This example would just make one run: n2o in band 7.  A detailed description of all the input parameters is in the main comment section of lblnew-bestfit's main program. `commitnumber`  can be anything of your choosing, a label for the run.  I usually set it to the commit id that the HEAD of my git repository for lblnew-bestfit is currently pointing to.  

3. Start the runs.
   The lblnew-bestfit calculations are computationally expensive and time consuming, so if you are on a cluster where running such programs on the head node  is prohibited, beware.  On the cluster I'm working on, `bsub` command is available, so I use these to run each of the runs defined in the above list in parallel on the computing nodes.
   ```
   pipeline.pipeline_fortran_bsub(params=params, setup=setup_bestfit)
   ```  
   Check the status of the submitted runs with:
   ```
   !bjobs
   ```
   Once all the runs have completed, you can do the following to run the analysis and to automatically commit the analysis notebooks to the analysis git repository:
   ```
   gprocs = pipeline.pipeline_ipynb2git(params=params, setup=setup_bestfit)
   ```
   where `gprocs` is a list of `subprocess.Popen()` objects, one for the git-commit of each run defined in `params`.

   If you want to make the runs on the head node, or on your local machine, you can do the following to run lblnew-bestfit, then the analysis and then the git-commit:
   ```
   gprocs = pipeline.pipeline_fortran2ipynb2git(params=params, setup=setup_bestfit)
   ```
   where `gprocs` is a list of `subprocess.Popen()` objects, one for the git-commit of each run defined in `params`. 

You might find the workflow in the [run_lblnew-bestfit.ipynb] notebook useful.


# lblnew-overlap
lblnew-overlap is the version of lblnew that runs for one or more gases within a single spectral band.  For example, it can be run for H2O+CO2 in band 3, but not for H2O+CO2 from band 3 to band 5.  The hyperparameters of the new k-distribution model are not set as input, but as internal parameters in the code.  We normally use the bestfit sets obtained from the lblnew-bestfit runs for these.  

The results produced by lblnew-overlap are the fluxes and cooling rates at each atmosphere level/layer, at each diffusivity (for the k-distribution results).

## How to run lblnew-overlap?  
lblnew-overlap is written in Fortran.  After obtaining the source code, the input parameter values can be edited in the main program, then it can be compiled and run.  Alternatively, climatools can be used to define and pass input parameter values to run lblnew-overlap.

#### Setting up climatools to run lblnew-overlap  
In order to use climatools to run lblnew-overlap, it first needs to know where the source code for lblnew-overlap is and where you intend to run lblnew-overlap and save its output files:

1. Suppose your lblnew-overlap source code is in the `~/lblnew-overlap` directory, then you need to edit the file [climatools/climatools/lblnew/setup_overlap.py] such that `DIR_SRC = '~/lblnew-overlap/'`.

2. If you choose `'~/lblnew_runs'` to be the directory under which to make lblnew-overlap runs and save their output files, then you need to edit the file [climatools/climatools/lblnew/pipeline.py] such that, inside the function `get_dir_case`, `dir_case` is set to
   ```
   dir_case = os.path.join(
     '~/lblnew_runs',                                                  
     setup.get_dir_from_param(param)) 
   ```
   This will be the directory under which a sub-directory will be automatically created for each clirad-lw run, whose path will indicate the input parameter values of the run.  **Note**: Because pipeline.py is shared between lblnew-bestfit and lblnew-overlap, this directory is the same.

#### Running lblnew-overlap with climatools  
Once climatools has been set up, you can use it to run lblnew-overlap.
1. First, import the following modules:  
```
import climatools.lblnew.setup_overlap as setup_overlap
import climatools.lblnew.pipeline as pipeline
```

2. Specify the input parameter values for your runs, in the form of list of 
 dictionaries. For example:
   ```
   params = [{'atmpro': 'mls',
              'band': '3a',
              'commitnumber': 'a22ab94',
              'dv': 0.05,
              'molecule': {'co2': 0.0008, 'h2o': 'atmpro', 'n2o': 3.2e-07},
              'nv': 20,
              'tsfc': 294}]
   ```
   Each dictionary in the list represents a run.  This example would just make one run: co2+h2o+n2o in band 3a.  A detailed description of all the input parameters is in the main comment section of lblnew-overlap's main program. `commitnumber`  can be anything of your choosing, a label for the run.  I usually set it to the commit id that the HEAD of my git repository for lblnew-overlap is currently pointing to.  

3. Start the runs.
   The lblnew-overlap calculations are computationally expensive and time consuming, so if you are on a cluster where running such programs on the head node  is prohibited, beware.  On the cluster I'm working on, the `bsub` command is available, so I use this to run each of the runs defined in the above list in parallel on the computing nodes.
   ```
   pipeline.pipeline_fortran_bsub(params=params, setup=setup_overlap)
   ```  
   Check the status of the submitted runs with:
   ```
   !bjobs
   ```
   Once all the runs have completed, you can do the following to run the analysis and to automatically commit the analysis notebooks to the analysis git repository:
   ```
   gprocs = pipeline.pipeline_ipynb2git(params=params, setup=setup_overlap)
   ```
   where `gprocs` is a list of `subprocess.Popen()` objects, one for the git-commit of each run defined in `params`.

   If you want to make the runs on the head node, or on your local machine, you can do the following to run lblnew-overlap, then the analysis and then the git-commit:
   ```
   gprocs = pipeline.pipeline_fortran2ipynb2git(params=params, setup=setup_overlap)
   ```
   where `gprocs` is a list of `subprocess.Popen()` objects, one for the git-commit of each run defined in `params`. 

You might find it useful to use the workflow in the [run_lblnew-overlap.ipynb] notebook.

#### How to update k-distribution model's hyperparameters?  
To have lblnew-overlap use the bestfit hyperparameters saved in [climatools/lblnew/bestfit_params.py], run the [climatools/notebooks/kdist_param_to_F77.ipynb] notebook.  




[climatools/climatools/lblnew/setup_bestfit.py]:../tree/develop/climatools/lblnew/setup_bestfit.py
[climatools/climatools/lblnew/setup_overlap.py]:../tree/develop/climatools/lblnew/setup_overlap.py
[climatools/climatools/lblnew/pipeline.py]:../tree/develop/climatools/lblnew/pipeline.py
[climatools/lblnew/bestfit_params.py]:../tree/develop/climatools/lblnew/bestfit_params.py

[run_lblnew-bestfit.ipynb]:../tree/develop/climatools/notebooks/run_lblnew-bestfit.ipynb
[run_lblnew-overlap.ipynb]:../tree/develop/climatools/notebooks/run_lblnew-overlap.ipynb
[climatools/notebooks/kdist_param_to_F77.ipynb]:../tree/develop/climatools/notebooks/kdist_param_to_F77.ipynb