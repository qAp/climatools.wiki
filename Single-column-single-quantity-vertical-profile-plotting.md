## Conveniently plot one-dimensional `xarray.DataArray`
The `.climaviz.plot` method can now be supplied with keyword arguments to adjust the axes' scales and directions, to indicate that the index values are to be plotted on the y-axis instead of on the x-axis, and to constrain the variable's axis' limits based on variable values over a specified range on the index's axis.
```
import numpy as np
import xarray as xr
import matplotlib 
import matplotlib.pyplot as plt
import climatools.plot.plot

x = np.linspace(-30, 30, 1000)
y = .02 * (x - 3) * (x - 7) * (x + 20) + 30 * np.sin(x) + 300
y1 = .05 * (x - 5) * (x + 5) * np.cos(x) + 40

da = xr.DataArray(data=y, dims=['x'], coords=[x], name='y')
da1 = xr.DataArray(data=y1, dims=['x'], coords=[x], name='y')

# plot the index on the y-axis
da.climaviz.plot(index_on_yaxis=True, figsize=(5, 7))
da1.climaviz.plot(index_on_yaxis=True, xscale='log', yincrease=False,
                  varlim_from_indexrange=(-25, -10))
```
![1d plot example]
(https://github.com/qAp/climatools/blob/master/climatools/examples/1d_plotting/1dplot_example.png)