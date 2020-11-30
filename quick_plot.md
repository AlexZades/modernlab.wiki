**quick_plot(**_xdata, ydata, xname = None, yname = None, title = None, fitname = None, dataname = None, yerror = None, xerror = None, fit = None, y_bar = False, x_bar = False, legend = False, guesses = None, return_raw = False, show = False_**)** 
***
### About
Plots data using _matplotlib.pyplot_ with the ability to add tiles, a fit line, error bars, and more. Used to plot basic plots quickly. Please refer to the notes for best practices for details on how to use the function properly.

***

 ### Parameters
> **xdata : _array_like_**
> - x position of data points  

> **ydata : _array_like_** 
> - y position of data points

> **xname : _string_, optional**
> - name of x axis 

> **yname : _string_, optional**
> - name of y axis 

> **title : _string_, optional**
> - plot title

> **fitname : _string_, optional**
> - name of fit line to be displayed in the legend

> **dataname : _string_, optional**
> - name shown in legend for the graphed data points

> **yerror : _array_like_** 
> - error values for each value in the ydata array

> **xerror : _array_like_** 
> - error values for each value in the xdata array
 
> **fit : _callable_, optional**
> - function to fit to the xdata and ydata see f parameter in [scipy.optimize.curve_fit](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.curve_fit.html)

> **y_bar : _boolean_, optional**
> - determines if vertical error bars are graphed with the xdata and ydata 

> **x_bar : _boolean_, optional**
> - determines if horizontal error bars are graphed with the xdata and ydata 

> **legend : _boolean_, optional**
> - determines if legend is graphed

> **guesses : _array_like_, optional**
> - starting guesses for fit function using p0 parameter in [scipy.optimize.curve_fit](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.curve_fit.html)

> **return_raw : _boolean_, optional**
> - if true will return Raw_parameters instead of Parameters

> **show : _boolean_, optional** 
> - if true will show the plot _(in ipynb notebooks this happens automatically so there is no need to use this)_

### Returns
> **Parameters: _list_**
> - a list of strings containing the name of each parameter in the fit function along with its value and uncertainty

> **Raw_Parameters: _list_**
> - a list containing a list of values for the fit parameters and list of values for the uncertainty in the fit parameters

***
### Notes
> xdata and ydata must be the same length in order to graph using [matplotlib.pyplot.plot](https://matplotlib.org/api/_as_gen/matplotlib.pyplot.plot.html)  
> If fitting data quick_plot make sure _fit_'s first parameter will take _xdata_ as a valid input.
***
### Examples
    import numpy as np
    from modernlab import quick_plot
Import quick_plot from modernlab 
 
    x = [1,2,3,4,5]
    y = [10,15,25,30,40]
    
    quick_plot(x,y)
Plot x and y list using quick_plot, this will output a graph with no titles autoscaled to the data set.  
<img src="https://i.imgur.com/qeoyOUs.png " alt="Simple plot example]" width="400"/>  
Adding titles is easy, just put the x-axis name, y-axis name, and title right after the data parameters.   

    x_axis = "Distance (m)"
    y_axis = "Height (m)"
    title = "Hight of ball over distance"
    
    quick_plot(x,y,x_axis,y_axis,title)

This results in the same plot but with fancy titles  
<img src="https://i.imgur.com/odB2HYH.png" alt="Simple plot with titles]" width="400"/>  

You can also just call the arguments by name instead of using them positionally to get the same result  

    quick_plot(x, y, xname = x_axis, yname = y_axis, title = title)

The main appeal to quick_plot is you can do everything in one line without 5 lines of calls to matplotlib.pyplot

    quick_plot(x,y,"Distance (M)","Hight (M)", "Hight of ball over distance")

<img src="https://i.imgur.com/mxkOs1v.png" alt="Simple plot with titles 2]" width="400"/>  


