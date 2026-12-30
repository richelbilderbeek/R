# Call internal functions

Packages on CRAN should not use `:::` to call internal functions.
This is a problem when a package creates a script that needs these,
for example, to run code on a parallel cluster.

One solution is to export a function that calls internal functions.
This is an idea by Duncan Murdoch, from
[the R-package-devel mailing list](https://stat.ethz.ch/mailman/listinfo/r-package-devel):

```r
#' Call an internal function of this package
#' @param function_name name of the internal function
#' @param ... the arguments of that function
#' @export
call_internal <- function(function_name, ...) {
  internal_function <- get(
    function_name,
    envir = asNamespace("my_package"),
    mode = "function"
  )
  internal_function(...)
}
```

In the script, replace this:

```r
my_package:::my_internal_function(x = 42)
```

by this:

```r
my_package::call_internal("my_internal_function", x = 42)
```

Another solution is to export the function
and add `@keywords internal` to its documentation,
so that it is not shown in the package index.
