**variational_error(**_func, params, error, param_id_**)**

***
### About
Propagates error through a function using the variational method. If there is uncertainty in a value and you need to propagate that uncertainty through a function the variation_error function will calculate the value of the function with maximum uncertainty added to a parameter and subtracted from a parameter and return the average of the absolute value of the difference. 

***
### Parameters  
> **func : _callable_**
> - function to propagate error through 

> **params : _list_**
> - list of parameters used in _func_

> **error : _list_**
> - list of errors on parameters in order of appearance in _params_

> **param_id : _list_**
> - list of indices of which values in _params_ the values in _error_ are applied to.

### Returns  
> **Error: _float_**
> - the error in the function

***
### Notes
> **_params, error, and param_id_** must all be lists of a numerical data type   
> **_func_** must return a numerical value.
