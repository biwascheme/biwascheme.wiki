## Creating new Scheme Function in JavaScript
to create new scheme function you must use **BiwaScheme.define_libfunc**.
this function have 4 arguments:

 * name of the function 
 * minimum argument (can be set to 0) 
 * maximum number of arguments (can be set to null) 
 * function with one arguments which is array of arguments passed to newly created function in scheme.

if minimum is set to 0 and maximum is set to null, function will have any number of arguments.
```javascript
BiwaScheme.define_libfunc("add", 2, 2, function(args) {
    assert_number(args[0]);
    assert_number(args[1]);
    return args[0] + args[1];
});
```
This define new function that you can call from scheme:

```scheme
(display (add 2 3))
```

In function you can check for specific types with one of assert series of functions. if function don't return anything it must return **BiwaScheme.undef** otherwise it throw exception which is catch by error function passed as argument to class **BiwaScheme.Interpreter**
if you want to return a list you can convert Array to list using Array::to_list() method.

## Create Lisp Macros
