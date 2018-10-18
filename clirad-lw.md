# CLIRAD-LW

## How to run clirad-lw?  
clirad-lw is written in Fortran.  After obtaining the source code, the input parameter values can be edited in the main program, then it can be compiled and run.  Alternatively, climatools can be used to define and pass input parameter values to run clirad-lw.  

#### Setting up climatools to run clirad-lw  
In order to use climatools to run clirad-lw, it first needs to know where the source code for clirad-lw is and where you intend to run clirad-lw and save its output files:
  
1. Suppose your clirad-lw source code is in the `~/cliradlw` directory, then you  need to edit the file [climatools/climatools/cliradlw/setup.py] such that `DIR_SRC = '~/cliradlw/'`.

2. If you choose `~/clirad-lw_runs` to be the directory under which to make clirad-lw runs and save their output files, then you need to edit [climatools/climatools/cliradlw/pipeline.py] such that, inside the function `get_fortran_dir`, `dir_case` is set to 
   ```                                                                   
    dir_case = os.path.join(
        '~/clirad-lw_runs',                                                  
        setup.get_dir_from_param(param)) 
   ```

 This will be the directory under which a sub-directory will be automatically created for each clirad-lw run, whose path will indicate the input parameter values of the run.   


#### Running clirad-lw with climatools  
Once climatools has been set up, you can use it to run clirad-lw.  
1. First, import the following modules:
   ```
   import climatools.cliradlw.setup as setup
   import climatools.cliradlw.pipeline as pipeline
   ```

2. Specify the input parameter values for your run, in the form of a Python dictionary.  For example:
   ```
   param = {'atmpro': 'mls',
            'band': [ 6, 7, 10, 11],
            'commitnumber': '523cbb7',
            'molecule': {'ch4': 1.8e-06,
                         'h2o': 'atmpro',
                         'n2o': 3.2e-07,
                         'o3': 'atmpro'},
            'tsfc': 294}
   ```
   for a run in which h2o, o3, n2o and ch4 are present in an mid-latitude 
summer atmosphere, for spectral bands 6, 7, 10 and 11.  h2o and o3's concentrations follow those in the mid-latitude profile.  ch4 and n2o's concentrations are 3.2e-7 pppv and 1.8e-6 pppv, respectively.  The surface temperature is 294 K.  `commitnumber` can be anything of your choosing, a label for the run.  I usually use it for the commit that the HEAD of my clirad-lw git repository is currently pointing to.

3. Start the run:
   ```
   fproc = pipeline.run_fortran(param=param, setup=setup)
   ```
   where `fproc` is a `subprocess.Popen()` object.

4. Check how the run ended:
   If `fproc.poll()` returns 0, then chances are that the run finished successfully.  Otherwise, you can look at the standard error and output from the subprocess:
   ```
   out, err = fproc.communicate()
   print(out.decode('utf-8'))
   print(err.decode('utf-8'))
   ```
You might find it useful to use the workflow in the [run_cliradlw.ipynb] notebook.




## How to update model parameters?  
To change, or update, the k-distribution model parameters in clirad-lw, run both the [get_kdist_bestfits_F77.ipynb] and [get_kdist_ktable_F77.ipynb] notebook.

*Details*  
The former notebook updates the hyperparameters of the k-distribution model, while the latter updates the parameters (the k-tables).  The update uses the bestfit hyperparameters saved at [climatools/lblnew/bestfit_params.py] and looks for where lblnew-bestfit runs for these took place.  It then loads these lblnew-bestfit runs' k-tables, writes them as valid Fortran into clirad-lw's source code.  




[run_cliradlw.ipynb]:../../tree/develop/climatools/notebooks/run_cliradlw.ipynb
[climatools/climatools/cliradlw/setup.py]:../tree/develop/climatools/cliradlw/setup.py
[climatools/climatools/cliradlw/pipeline.py]:../tree/develop/climatools/cliradlw/pipeline.py
[get_kdist_bestfits_F77.ipynb]:../tree/develop/climatools/notebooks/get_kdist_bestfits_F77.ipynb
[get_kdist_ktable_F77.ipynb]:../tree/develop/climatools/notebooks/get_kdist_ktable_F77.ipynb
[climatools/lblnew/bestfit_params.py]:../tree/develop/climatools/lblnew/bestfit_params.py
