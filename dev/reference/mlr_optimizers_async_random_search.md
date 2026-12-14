# Asynchronous Optimization via Random Search

`OptimizerAsyncRandomSearch` class that implements a simple Random
Search.

## Source

Bergstra J, Bengio Y (2012). “Random Search for Hyper-Parameter
Optimization.” *Journal of Machine Learning Research*, **13**(10),
281–305. <https://jmlr.csail.mit.edu/papers/v13/bergstra12a.html>.

## Dictionary

This [Optimizer](https://bbotk.mlr-org.com/dev/reference/Optimizer.md)
can be instantiated via the
[dictionary](https://mlr3misc.mlr-org.com/reference/Dictionary.html)
[mlr_optimizers](https://bbotk.mlr-org.com/dev/reference/mlr_optimizers.md)
or with the associated sugar function
[`opt()`](https://bbotk.mlr-org.com/dev/reference/opt.md):

    mlr_optimizers$get("async_random_search")
    opt("async_random_search")

## Super classes

[`Optimizer`](https://bbotk.mlr-org.com/dev/reference/Optimizer.md) -\>
[`OptimizerAsync`](https://bbotk.mlr-org.com/dev/reference/OptimizerAsync.md)
-\> `OptimizerAsyncRandomSearch`

## Methods

### Public methods

- [`OptimizerAsyncRandomSearch$new()`](#method-OptimizerAsyncRandomSearch-initialize)

- [`OptimizerAsyncRandomSearch$clone()`](#method-OptimizerAsyncRandomSearch-clone)

Inherited methods

- [`Optimizer$format()`](https://bbotk.mlr-org.com/dev/reference/Optimizer.html#method-format)
- [`Optimizer$help()`](https://bbotk.mlr-org.com/dev/reference/Optimizer.html#method-help)
- [`Optimizer$print()`](https://bbotk.mlr-org.com/dev/reference/Optimizer.html#method-print)
- [`OptimizerAsync$optimize()`](https://bbotk.mlr-org.com/dev/reference/OptimizerAsync.html#method-optimize)

------------------------------------------------------------------------

### `OptimizerAsyncRandomSearch$new()`

Creates a new instance of this
[R6](https://r6.r-lib.org/reference/R6Class.html) class.

#### Usage

    OptimizerAsyncRandomSearch$new()

------------------------------------------------------------------------

### `OptimizerAsyncRandomSearch$clone()`

The objects of this class are cloneable with this method.

#### Usage

    OptimizerAsyncRandomSearch$clone(deep = FALSE)

#### Arguments

- `deep`:

  Whether to make a deep clone.

## Examples

``` r
# example only runs if a Redis server is available
if (mlr3misc::require_namespaces(c("rush", "redux", "mirai"), quietly = TRUE) &&
  redux::redis_available()) {
# define the objective function
fun = function(xs) {
  list(y = - (xs[[1]] - 2)^2 - (xs[[2]] + 3)^2 + 10)
}

# set domain
domain = ps(
  x1 = p_dbl(-10, 10),
  x2 = p_dbl(-5, 5)
)

# set codomain
codomain = ps(
  y = p_dbl(tags = "maximize")
)

# create objective
objective = ObjectiveRFun$new(
  fun = fun,
  domain = domain,
  codomain = codomain,
  properties = "deterministic"
)

# start workers
rush::rush_plan(worker_type = "mirai")
mirai::daemons(1)

# initialize instance
instance = oi_async(
  objective = objective,
  terminator = trm("evals", n_evals = 20)
)

# load optimizer
optimizer = opt("async_random_search")

# trigger optimization
optimizer$optimize(instance)

# all evaluated configurations
instance$archive

# best performing configuration
instance$archive$best()

# covert to data.table
as.data.table(instance$archive)
}
#>        state          x1        x2           y        timestamp_xs
#>       <char>       <num>     <num>       <num>              <POSc>
#>  1: finished -2.11085866  3.149893  -44.720348 2026-12-14 10:24:13
#>  2: finished -8.33732121  3.178398 -135.032815 2026-12-14 10:24:13
#>  3: finished -7.78396197  2.105379 -111.790803 2026-12-14 10:24:13
#>  4: finished  5.92632791 -4.231512   -6.932672 2026-12-14 10:24:13
#>  5: finished  0.98995613  2.678818  -23.269168 2026-12-14 10:24:13
#>  6: finished -3.50214144  1.111543  -37.178342 2026-12-14 10:24:13
#>  7: finished  2.77985531  4.933030  -53.541141 2026-12-14 10:24:13
#>  8: finished  9.86020590  0.052479  -61.100465 2026-12-14 10:24:13
#>  9: finished -4.77089430  4.984108  -99.590989 2026-12-14 10:24:13
#> 10: finished  8.62827623  3.264048  -73.172348 2026-12-14 10:24:13
#> 11: finished  5.20608164 -2.035465   -1.209287 2026-12-14 10:24:13
#> 12: finished -0.97588025  1.013553  -14.964468 2026-12-14 10:24:13
#> 13: finished -9.42569878  0.916582 -135.886207 2026-12-14 10:24:13
#> 14: finished  0.07085662  3.202987  -32.198639 2026-12-14 10:24:13
#> 15: finished -6.61173459  1.705343  -86.302224 2026-12-14 10:24:13
#> 16: finished  8.34573561  3.714461  -75.352353 2026-12-14 10:24:13
#> 17: finished -8.96971468 -3.263809 -110.404235 2026-12-14 10:24:13
#> 18: finished  1.89838435  2.698046  -22.478057 2026-12-14 10:24:13
#> 19: finished -2.71425870  1.813992  -35.398750 2026-12-14 10:24:13
#> 20: finished  1.30114551 -4.177370    8.125403 2026-12-14 10:24:13
#>        state          x1        x2           y        timestamp_xs
#>       <char>       <num>     <num>       <num>              <POSc>
#>                            worker_id        timestamp_ys
#>                               <char>              <POSc>
#>  1: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#>  2: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#>  3: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#>  4: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#>  5: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#>  6: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#>  7: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#>  8: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#>  9: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#> 10: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#> 11: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#> 12: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#> 13: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#> 14: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#> 15: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#> 16: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#> 17: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#> 18: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#> 19: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#> 20: narrow_xinjiangovenator_9d324f10 2026-12-14 10:24:13
#>                            worker_id        timestamp_ys
#>                               <char>              <POSc>
#>                                     keys x_domain_x1 x_domain_x2
#>                                   <char>       <num>       <num>
#>  1: 7e3e58ee-9888-4381-afd1-7389f2ee34d3 -2.11085866    3.149893
#>  2: 67aed418-63e2-4f74-99c6-53b52a5625cc -8.33732121    3.178398
#>  3: 40546de8-f27d-45e4-8384-28cbc77540c9 -7.78396197    2.105379
#>  4: 500785b4-0609-4426-987e-2a012fb06346  5.92632791   -4.231512
#>  5: 68c38f1b-ddb7-427e-9e18-025e21c11bd3  0.98995613    2.678818
#>  6: c919a8f4-97db-4ca7-9988-ae3a0f114eda -3.50214144    1.111543
#>  7: 9c754071-b511-475b-be4e-9980062f7f17  2.77985531    4.933030
#>  8: 8d4b3edc-7fad-42cc-87f7-ba35b1452eb7  9.86020590    0.052479
#>  9: 59799af4-f456-47c9-bdc8-01f5b4e07c97 -4.77089430    4.984108
#> 10: 50715b50-1851-4426-b6d6-f4a4ceb3de54  8.62827623    3.264048
#> 11: ddb04db2-73ce-44f0-bdcb-b6d9d02f43f4  5.20608164   -2.035465
#> 12: df324f2f-c0f8-4e44-b916-c1ab0f58a833 -0.97588025    1.013553
#> 13: c4921383-4e55-4720-a38e-10b084a6be0f -9.42569878    0.916582
#> 14: 18f78c42-6d01-42f2-ba7f-f9e9ac5ce961  0.07085662    3.202987
#> 15: 53f7b988-3460-46c9-b8a9-fed0441baef7 -6.61173459    1.705343
#> 16: a6bd6ae1-8820-4bae-9b39-2b04940c831a  8.34573561    3.714461
#> 17: 4204c090-f295-41b7-bbfe-ad0a25b31cc5 -8.96971468   -3.263809
#> 18: 2fbd57b6-9504-47fe-99ce-b93a4c0cdae3  1.89838435    2.698046
#> 19: d3093c54-8f53-4498-92cf-d7235645446b -2.71425870    1.813992
#> 20: 54aeee45-2dfa-42c7-a680-fe9a7d911e77  1.30114551   -4.177370
#>                                     keys x_domain_x1 x_domain_x2
#>                                   <char>       <num>       <num>
```
