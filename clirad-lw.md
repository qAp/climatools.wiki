# CLIRAD-LW

To run the clirad-lw that is based on the new k-distribution model, use the [run_cliradlw.ipynb] notebook.  In this notebook, specify the values for the input parameters in a Python dictionary.  For example:

```
{'atmpro': 'mls',
 'band': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11],
 'commitnumber': '523cbb7',
 'molecule': {'ch4': 1.8e-06,
              'co2': 0.0004,
              'h2o': 'atmpro',
              'n2o': 3.2e-07,
              'o3': 'atmpro'},
 'tsfc': 294}
```

Then, do the following:

```
import climatools.cliradlw.setup as setup
import climatools.cliradlw.pipeline as pipeline

fproc = pipeline.run_fortran(param=param, setup=setup)
```

[run_cliradlw.ipynb]:../tree/develop/climatools/notebooks/run_cliradlw.ipynb


