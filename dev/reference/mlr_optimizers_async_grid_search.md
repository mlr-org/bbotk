# Asynchronous Optimization via Grid Search

`OptimizerAsyncGridSearch` class that implements a grid search. The grid
is constructed as a Cartesian product over discretized values per
parameter, see
[`paradox::generate_design_grid()`](https://paradox.mlr-org.com/reference/generate_design_grid.html).
The points of the grid are evaluated in a random order.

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

    mlr_optimizers$get("async_grid_search")
    opt("async_grid_search")

## Parameters

- `batch_size`:

  `integer(1)`  
  Maximum number of points to try in a batch.

## Super classes

[`Optimizer`](https://bbotk.mlr-org.com/dev/reference/Optimizer.md) -\>
[`OptimizerAsync`](https://bbotk.mlr-org.com/dev/reference/OptimizerAsync.md)
-\> `OptimizerAsyncGridSearch`

## Methods

### Public methods

- [`OptimizerAsyncGridSearch$new()`](#method-OptimizerAsyncGridSearch-initialize)

- [`OptimizerAsyncGridSearch$optimize()`](#method-OptimizerAsyncGridSearch-optimize)

- [`OptimizerAsyncGridSearch$clone()`](#method-OptimizerAsyncGridSearch-clone)

Inherited methods

- [`Optimizer$format()`](https://bbotk.mlr-org.com/dev/reference/Optimizer.html#method-format)
- [`Optimizer$help()`](https://bbotk.mlr-org.com/dev/reference/Optimizer.html#method-help)
- [`Optimizer$print()`](https://bbotk.mlr-org.com/dev/reference/Optimizer.html#method-print)

------------------------------------------------------------------------

### `OptimizerAsyncGridSearch$new()`

Creates a new instance of this
[R6](https://r6.r-lib.org/reference/R6Class.html) class.

#### Usage

    OptimizerAsyncGridSearch$new()

------------------------------------------------------------------------

### `OptimizerAsyncGridSearch$optimize()`

Starts the asynchronous optimization.

#### Usage

    OptimizerAsyncGridSearch$optimize(inst)

#### Arguments

- `inst`:

  ([OptimInstance](https://bbotk.mlr-org.com/dev/reference/OptimInstance.md)).

#### Returns

[data.table::data.table](https://rdrr.io/pkg/data.table/man/data.table.html).

------------------------------------------------------------------------

### `OptimizerAsyncGridSearch$clone()`

The objects of this class are cloneable with this method.

#### Usage

    OptimizerAsyncGridSearch$clone(deep = FALSE)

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
optimizer = opt("async_grid_search", resolution = 10)

# trigger optimization
optimizer$optimize(instance)

# all evaluated configurations
instance$archive

# best performing configuration
instance$archive$best()

# covert to data.table
as.data.table(instance$archive)
}
#>         state         x1         x2          y        timestamp_xs
#>        <char>      <num>      <num>      <num>              <POSc>
#>   1: finished -10.000000 -5.0000000 -138.00000 2026-12-14 10:24:09
#>   2: finished -10.000000 -3.8888889 -134.79012 2026-12-14 10:24:09
#>   3: finished -10.000000 -2.7777778 -134.04938 2026-12-14 10:24:09
#>   4: finished -10.000000 -1.6666667 -135.77778 2026-12-14 10:24:09
#>   5: finished -10.000000 -0.5555556 -139.97531 2026-12-14 10:24:09
#>   6: finished -10.000000  0.5555556 -146.64198 2026-12-14 10:24:09
#>   7: finished -10.000000  1.6666667 -155.77778 2026-12-14 10:24:09
#>   8: finished -10.000000  2.7777778 -167.38272 2026-12-14 10:24:09
#>   9: finished -10.000000  3.8888889 -181.45679 2026-12-14 10:24:09
#>  10: finished -10.000000  5.0000000 -198.00000 2026-12-14 10:24:09
#>  11: finished  -7.777778 -5.0000000  -89.60494 2026-12-14 10:24:09
#>  12: finished  -7.777778 -3.8888889  -86.39506 2026-12-14 10:24:09
#>  13: finished  -7.777778 -2.7777778  -85.65432 2026-12-14 10:24:09
#>  14: finished  -7.777778 -1.6666667  -87.38272 2026-12-14 10:24:09
#>  15: finished  -7.777778 -0.5555556  -91.58025 2026-12-14 10:24:09
#>  16: finished  -7.777778  0.5555556  -98.24691 2026-12-14 10:24:09
#>  17: finished  -7.777778  1.6666667 -107.38272 2026-12-14 10:24:09
#>  18: finished  -7.777778  2.7777778 -118.98765 2026-12-14 10:24:09
#>  19: finished  -7.777778  3.8888889 -133.06173 2026-12-14 10:24:09
#>  20: finished  -7.777778  5.0000000 -149.60494 2026-12-14 10:24:09
#>  21:   failed  10.000000  5.0000000         NA 2026-12-14 10:24:09
#>  22:   failed  10.000000  3.8888889         NA 2026-12-14 10:24:09
#>  23:   failed  10.000000  2.7777778         NA 2026-12-14 10:24:09
#>  24:   failed  10.000000  1.6666667         NA 2026-12-14 10:24:09
#>  25:   failed  10.000000  0.5555556         NA 2026-12-14 10:24:09
#>  26:   failed  10.000000 -0.5555556         NA 2026-12-14 10:24:09
#>  27:   failed  10.000000 -1.6666667         NA 2026-12-14 10:24:09
#>  28:   failed  10.000000 -2.7777778         NA 2026-12-14 10:24:09
#>  29:   failed  10.000000 -3.8888889         NA 2026-12-14 10:24:09
#>  30:   failed  10.000000 -5.0000000         NA 2026-12-14 10:24:09
#>  31:   failed   7.777778  5.0000000         NA 2026-12-14 10:24:09
#>  32:   failed   7.777778  3.8888889         NA 2026-12-14 10:24:09
#>  33:   failed   7.777778  2.7777778         NA 2026-12-14 10:24:09
#>  34:   failed   7.777778  1.6666667         NA 2026-12-14 10:24:09
#>  35:   failed   7.777778  0.5555556         NA 2026-12-14 10:24:09
#>  36:   failed   7.777778 -0.5555556         NA 2026-12-14 10:24:09
#>  37:   failed   7.777778 -1.6666667         NA 2026-12-14 10:24:09
#>  38:   failed   7.777778 -2.7777778         NA 2026-12-14 10:24:09
#>  39:   failed   7.777778 -3.8888889         NA 2026-12-14 10:24:09
#>  40:   failed   7.777778 -5.0000000         NA 2026-12-14 10:24:09
#>  41:   failed   5.555556  5.0000000         NA 2026-12-14 10:24:09
#>  42:   failed   5.555556  3.8888889         NA 2026-12-14 10:24:09
#>  43:   failed   5.555556  2.7777778         NA 2026-12-14 10:24:09
#>  44:   failed   5.555556  1.6666667         NA 2026-12-14 10:24:09
#>  45:   failed   5.555556  0.5555556         NA 2026-12-14 10:24:09
#>  46:   failed   5.555556 -0.5555556         NA 2026-12-14 10:24:09
#>  47:   failed   5.555556 -1.6666667         NA 2026-12-14 10:24:09
#>  48:   failed   5.555556 -2.7777778         NA 2026-12-14 10:24:09
#>  49:   failed   5.555556 -3.8888889         NA 2026-12-14 10:24:09
#>  50:   failed   5.555556 -5.0000000         NA 2026-12-14 10:24:09
#>  51:   failed   3.333333  5.0000000         NA 2026-12-14 10:24:09
#>  52:   failed   3.333333  3.8888889         NA 2026-12-14 10:24:09
#>  53:   failed   3.333333  2.7777778         NA 2026-12-14 10:24:09
#>  54:   failed   3.333333  1.6666667         NA 2026-12-14 10:24:09
#>  55:   failed   3.333333  0.5555556         NA 2026-12-14 10:24:09
#>  56:   failed   3.333333 -0.5555556         NA 2026-12-14 10:24:09
#>  57:   failed   3.333333 -1.6666667         NA 2026-12-14 10:24:09
#>  58:   failed   3.333333 -2.7777778         NA 2026-12-14 10:24:09
#>  59:   failed   3.333333 -3.8888889         NA 2026-12-14 10:24:09
#>  60:   failed   3.333333 -5.0000000         NA 2026-12-14 10:24:09
#>  61:   failed   1.111111  5.0000000         NA 2026-12-14 10:24:09
#>  62:   failed   1.111111  3.8888889         NA 2026-12-14 10:24:09
#>  63:   failed   1.111111  2.7777778         NA 2026-12-14 10:24:09
#>  64:   failed   1.111111  1.6666667         NA 2026-12-14 10:24:09
#>  65:   failed   1.111111  0.5555556         NA 2026-12-14 10:24:09
#>  66:   failed   1.111111 -0.5555556         NA 2026-12-14 10:24:09
#>  67:   failed   1.111111 -1.6666667         NA 2026-12-14 10:24:09
#>  68:   failed   1.111111 -2.7777778         NA 2026-12-14 10:24:09
#>  69:   failed   1.111111 -3.8888889         NA 2026-12-14 10:24:09
#>  70:   failed   1.111111 -5.0000000         NA 2026-12-14 10:24:09
#>  71:   failed  -1.111111  5.0000000         NA 2026-12-14 10:24:09
#>  72:   failed  -1.111111  3.8888889         NA 2026-12-14 10:24:09
#>  73:   failed  -1.111111  2.7777778         NA 2026-12-14 10:24:09
#>  74:   failed  -1.111111  1.6666667         NA 2026-12-14 10:24:09
#>  75:   failed  -1.111111  0.5555556         NA 2026-12-14 10:24:09
#>  76:   failed  -1.111111 -0.5555556         NA 2026-12-14 10:24:09
#>  77:   failed  -1.111111 -1.6666667         NA 2026-12-14 10:24:09
#>  78:   failed  -1.111111 -2.7777778         NA 2026-12-14 10:24:09
#>  79:   failed  -1.111111 -3.8888889         NA 2026-12-14 10:24:09
#>  80:   failed  -1.111111 -5.0000000         NA 2026-12-14 10:24:09
#>  81:   failed  -3.333333  5.0000000         NA 2026-12-14 10:24:09
#>  82:   failed  -3.333333  3.8888889         NA 2026-12-14 10:24:09
#>  83:   failed  -3.333333  2.7777778         NA 2026-12-14 10:24:09
#>  84:   failed  -3.333333  1.6666667         NA 2026-12-14 10:24:09
#>  85:   failed  -3.333333  0.5555556         NA 2026-12-14 10:24:09
#>  86:   failed  -3.333333 -0.5555556         NA 2026-12-14 10:24:09
#>  87:   failed  -3.333333 -1.6666667         NA 2026-12-14 10:24:09
#>  88:   failed  -3.333333 -2.7777778         NA 2026-12-14 10:24:09
#>  89:   failed  -3.333333 -3.8888889         NA 2026-12-14 10:24:09
#>  90:   failed  -3.333333 -5.0000000         NA 2026-12-14 10:24:09
#>  91:   failed  -5.555556  5.0000000         NA 2026-12-14 10:24:09
#>  92:   failed  -5.555556  3.8888889         NA 2026-12-14 10:24:09
#>  93:   failed  -5.555556  2.7777778         NA 2026-12-14 10:24:09
#>  94:   failed  -5.555556  1.6666667         NA 2026-12-14 10:24:09
#>  95:   failed  -5.555556  0.5555556         NA 2026-12-14 10:24:09
#>  96:   failed  -5.555556 -0.5555556         NA 2026-12-14 10:24:09
#>  97:   failed  -5.555556 -1.6666667         NA 2026-12-14 10:24:09
#>  98:   failed  -5.555556 -2.7777778         NA 2026-12-14 10:24:09
#>  99:   failed  -5.555556 -3.8888889         NA 2026-12-14 10:24:09
#> 100:   failed  -5.555556 -5.0000000         NA 2026-12-14 10:24:09
#>         state         x1         x2          y        timestamp_xs
#>        <char>      <num>      <num>      <num>              <POSc>
#>                     worker_id        timestamp_ys
#>                        <char>              <POSc>
#>   1: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>   2: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>   3: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>   4: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>   5: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>   6: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>   7: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>   8: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>   9: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>  10: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>  11: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>  12: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>  13: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>  14: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>  15: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>  16: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>  17: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>  18: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>  19: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>  20: sinking_raccoon_faa34f0f 2026-12-14 10:24:10
#>  21:                     <NA>                <NA>
#>  22:                     <NA>                <NA>
#>  23:                     <NA>                <NA>
#>  24:                     <NA>                <NA>
#>  25:                     <NA>                <NA>
#>  26:                     <NA>                <NA>
#>  27:                     <NA>                <NA>
#>  28:                     <NA>                <NA>
#>  29:                     <NA>                <NA>
#>  30:                     <NA>                <NA>
#>  31:                     <NA>                <NA>
#>  32:                     <NA>                <NA>
#>  33:                     <NA>                <NA>
#>  34:                     <NA>                <NA>
#>  35:                     <NA>                <NA>
#>  36:                     <NA>                <NA>
#>  37:                     <NA>                <NA>
#>  38:                     <NA>                <NA>
#>  39:                     <NA>                <NA>
#>  40:                     <NA>                <NA>
#>  41:                     <NA>                <NA>
#>  42:                     <NA>                <NA>
#>  43:                     <NA>                <NA>
#>  44:                     <NA>                <NA>
#>  45:                     <NA>                <NA>
#>  46:                     <NA>                <NA>
#>  47:                     <NA>                <NA>
#>  48:                     <NA>                <NA>
#>  49:                     <NA>                <NA>
#>  50:                     <NA>                <NA>
#>  51:                     <NA>                <NA>
#>  52:                     <NA>                <NA>
#>  53:                     <NA>                <NA>
#>  54:                     <NA>                <NA>
#>  55:                     <NA>                <NA>
#>  56:                     <NA>                <NA>
#>  57:                     <NA>                <NA>
#>  58:                     <NA>                <NA>
#>  59:                     <NA>                <NA>
#>  60:                     <NA>                <NA>
#>  61:                     <NA>                <NA>
#>  62:                     <NA>                <NA>
#>  63:                     <NA>                <NA>
#>  64:                     <NA>                <NA>
#>  65:                     <NA>                <NA>
#>  66:                     <NA>                <NA>
#>  67:                     <NA>                <NA>
#>  68:                     <NA>                <NA>
#>  69:                     <NA>                <NA>
#>  70:                     <NA>                <NA>
#>  71:                     <NA>                <NA>
#>  72:                     <NA>                <NA>
#>  73:                     <NA>                <NA>
#>  74:                     <NA>                <NA>
#>  75:                     <NA>                <NA>
#>  76:                     <NA>                <NA>
#>  77:                     <NA>                <NA>
#>  78:                     <NA>                <NA>
#>  79:                     <NA>                <NA>
#>  80:                     <NA>                <NA>
#>  81:                     <NA>                <NA>
#>  82:                     <NA>                <NA>
#>  83:                     <NA>                <NA>
#>  84:                     <NA>                <NA>
#>  85:                     <NA>                <NA>
#>  86:                     <NA>                <NA>
#>  87:                     <NA>                <NA>
#>  88:                     <NA>                <NA>
#>  89:                     <NA>                <NA>
#>  90:                     <NA>                <NA>
#>  91:                     <NA>                <NA>
#>  92:                     <NA>                <NA>
#>  93:                     <NA>                <NA>
#>  94:                     <NA>                <NA>
#>  95:                     <NA>                <NA>
#>  96:                     <NA>                <NA>
#>  97:                     <NA>                <NA>
#>  98:                     <NA>                <NA>
#>  99:                     <NA>                <NA>
#> 100:                     <NA>                <NA>
#>                     worker_id        timestamp_ys
#>                        <char>              <POSc>
#>                                      keys condition x_domain_x1 x_domain_x2
#>                                    <char>    <list>       <num>       <num>
#>   1: a4d8731a-99b3-4f0e-b31c-2f7f1e41b25a    [NULL]  -10.000000  -5.0000000
#>   2: ebb8915a-2232-40cb-869e-9486eca75e95    [NULL]  -10.000000  -3.8888889
#>   3: 8a460faa-a741-4921-a178-4c27f0139049    [NULL]  -10.000000  -2.7777778
#>   4: 8728b144-46b4-442c-a3e9-b7bcad2d152f    [NULL]  -10.000000  -1.6666667
#>   5: c55a5a94-a320-48e8-b046-5e3875e92c08    [NULL]  -10.000000  -0.5555556
#>   6: 68be3b1e-f122-4c1a-8d8b-58d6c4afa86f    [NULL]  -10.000000   0.5555556
#>   7: b750f81b-f741-494a-895e-4f83e1103fb6    [NULL]  -10.000000   1.6666667
#>   8: a28ab311-ae5a-44bf-a07d-3d71cc32bfcc    [NULL]  -10.000000   2.7777778
#>   9: 2593cd16-0925-426f-88c2-3bc4cbf2e2d2    [NULL]  -10.000000   3.8888889
#>  10: 64903037-ed0a-4103-8a48-2f9ec231bfe7    [NULL]  -10.000000   5.0000000
#>  11: d567b2a5-b2a4-40b2-91de-d9be6cfacb2c    [NULL]   -7.777778  -5.0000000
#>  12: 8ef81ce4-c87f-43b0-9ca2-84da6ca48afe    [NULL]   -7.777778  -3.8888889
#>  13: 0cd3c22a-90d9-4a04-8b8c-cf4b24d047f2    [NULL]   -7.777778  -2.7777778
#>  14: 73499d1c-2a98-4ca5-a51c-73f750bb9eec    [NULL]   -7.777778  -1.6666667
#>  15: 60233636-1ce0-4d44-8d00-e953f5ae292b    [NULL]   -7.777778  -0.5555556
#>  16: 7f4b7839-824d-4721-959a-e27497054e20    [NULL]   -7.777778   0.5555556
#>  17: b536f505-df90-4b7b-b79f-c09c778e04a5    [NULL]   -7.777778   1.6666667
#>  18: a9990055-81f7-4b5c-86d6-4e83fb04dc5a    [NULL]   -7.777778   2.7777778
#>  19: 33b31979-bdd0-4e0c-afe0-92786af4d360    [NULL]   -7.777778   3.8888889
#>  20: d7a148b7-fc3c-4b8d-8c8d-459a5c42894c    [NULL]   -7.777778   5.0000000
#>  21: 98c59994-539c-43a7-8bd2-d04be89ec461 <list[1]>          NA          NA
#>  22: 6cd07242-d03a-4d38-bda0-c9af1bd17abc <list[1]>          NA          NA
#>  23: 221b89ed-b636-48f3-a447-708422c1c4b9 <list[1]>          NA          NA
#>  24: 9e332c2c-5deb-41bc-a4ff-ac43d0844214 <list[1]>          NA          NA
#>  25: 01527433-08e3-4079-97ba-f25ce3d7576d <list[1]>          NA          NA
#>  26: 0d0fd20b-3427-49fc-9304-96ef894ebf5d <list[1]>          NA          NA
#>  27: 5f42b49f-538d-4a64-b7de-4bcc9e906532 <list[1]>          NA          NA
#>  28: 1654802c-e474-4d07-8926-1540374c1b58 <list[1]>          NA          NA
#>  29: b3cf8c6e-e0e7-498e-8cda-7680a3af422b <list[1]>          NA          NA
#>  30: 06a9d800-0cc9-4296-a8f8-52aa19bf1f6d <list[1]>          NA          NA
#>  31: 6eb4b6b5-921a-4149-9a09-999722224586 <list[1]>          NA          NA
#>  32: 391dfb93-b711-49cc-84aa-ae94c7b70750 <list[1]>          NA          NA
#>  33: fa7cc937-cee8-4fe9-9dc4-86cedef89627 <list[1]>          NA          NA
#>  34: 9b4aa48d-31c9-4ae0-b29e-97d7d31bf388 <list[1]>          NA          NA
#>  35: 3931bf5a-0992-44de-a074-864dbec0345c <list[1]>          NA          NA
#>  36: 19d8399e-fcf4-4d96-92fa-374726b34151 <list[1]>          NA          NA
#>  37: 3ebad823-23ec-4af8-9db7-86f6c671a39b <list[1]>          NA          NA
#>  38: ae5cd722-24f4-46e8-865a-91ce91dcb2c1 <list[1]>          NA          NA
#>  39: 3dcee489-7bf2-4529-9cb3-257cfe81bb1f <list[1]>          NA          NA
#>  40: e6cb6709-854a-4d9e-a7f7-f54348311edd <list[1]>          NA          NA
#>  41: 696a1cfa-4114-4c81-bade-931cca2b7143 <list[1]>          NA          NA
#>  42: 6599446a-5950-4186-b860-ce0079882bbd <list[1]>          NA          NA
#>  43: 5bbd0beb-294f-4a09-86d7-cdcdddab8552 <list[1]>          NA          NA
#>  44: 988e8c14-0b08-4316-8b95-a31134717ae3 <list[1]>          NA          NA
#>  45: 4fc64002-f2d7-45f4-b6d5-7dbe2dd98abc <list[1]>          NA          NA
#>  46: 47aca2a5-499a-4aef-8d70-fbebf82aed80 <list[1]>          NA          NA
#>  47: d530cdcf-1e8c-484e-ac46-2b8d7433c4a3 <list[1]>          NA          NA
#>  48: 2ce8a82d-b40c-42fb-b053-56f4cab1f8d6 <list[1]>          NA          NA
#>  49: 291df551-3ca7-44c2-97ad-cf20836b4a73 <list[1]>          NA          NA
#>  50: 69994f28-0dfe-4b9d-a4bf-8388d2d25083 <list[1]>          NA          NA
#>  51: 5bd94b55-2190-40c0-9378-887067ac7a99 <list[1]>          NA          NA
#>  52: 7a92e798-85aa-40a1-aa00-da090fc47072 <list[1]>          NA          NA
#>  53: 7f0713b4-18ca-40f6-bb5c-7619966c2b64 <list[1]>          NA          NA
#>  54: b5e62154-9fa2-446d-ae66-28563fc559ce <list[1]>          NA          NA
#>  55: aee26f6e-137c-4bdd-9ebb-51e72886b404 <list[1]>          NA          NA
#>  56: 430775b2-0a82-45cd-a087-b3c59dab3494 <list[1]>          NA          NA
#>  57: f9adfb7d-b716-4ba0-a59d-c2b60dda0bdb <list[1]>          NA          NA
#>  58: b8eee222-be49-4655-af3a-e327e3880130 <list[1]>          NA          NA
#>  59: 2adcb759-4947-498f-b28b-74d306e39d38 <list[1]>          NA          NA
#>  60: 763bb62a-bb26-4ed3-bb12-1a08fe891d83 <list[1]>          NA          NA
#>  61: f4a5649b-5226-453c-a0c5-414ebb7cccac <list[1]>          NA          NA
#>  62: ad32b2c3-af7b-4f34-9430-503657cac334 <list[1]>          NA          NA
#>  63: c9c23a08-db9f-418e-8ad7-0991ef29b37a <list[1]>          NA          NA
#>  64: eb64c0be-d2d6-4961-82cd-52cba9845f2c <list[1]>          NA          NA
#>  65: c078642e-6aae-4584-ba86-8de79f3787d5 <list[1]>          NA          NA
#>  66: 4a9f52aa-9c21-44ff-b708-da50a2fb9c3d <list[1]>          NA          NA
#>  67: 1a665d5d-8c8c-4dab-ab78-9ed56ee9f9f8 <list[1]>          NA          NA
#>  68: 57ae7513-b991-43cc-bdb4-cff712af9ec6 <list[1]>          NA          NA
#>  69: 09e2f8b5-c2e2-42f7-a6ec-4564793be4ca <list[1]>          NA          NA
#>  70: 9fad94b4-c11b-4351-b96e-f5b6dbe227a9 <list[1]>          NA          NA
#>  71: f79f5320-9c5d-467c-bd00-5b448cb35f14 <list[1]>          NA          NA
#>  72: 9f16857b-7dde-4981-b647-8f6dc7178cf7 <list[1]>          NA          NA
#>  73: 038c669f-0f45-4a35-a307-3b77fe29132a <list[1]>          NA          NA
#>  74: a2b18731-0924-4995-ba3a-000c9b996a50 <list[1]>          NA          NA
#>  75: afdf73a0-920a-463e-ad01-78ec2b49c871 <list[1]>          NA          NA
#>  76: aa0aa7ae-251e-4577-a23c-3c2441c441d9 <list[1]>          NA          NA
#>  77: 938e5663-2e0d-42cb-bb2f-c4aee9c765bb <list[1]>          NA          NA
#>  78: aea5eeb1-3001-43d6-ac39-aff835869b93 <list[1]>          NA          NA
#>  79: 6a10fee0-f5b4-4c58-b778-25f1e4903808 <list[1]>          NA          NA
#>  80: 0f30390c-ed51-411a-b86e-32aecb9501e6 <list[1]>          NA          NA
#>  81: 835d90fc-7f9c-426d-8e8a-b3a122b6b2e1 <list[1]>          NA          NA
#>  82: 30978334-b462-4813-a50f-22c75190c7fd <list[1]>          NA          NA
#>  83: f88ca11f-671d-4ddb-b8da-f4bebfa70637 <list[1]>          NA          NA
#>  84: 50352c8e-1d7f-4d8c-8b96-850e540b8edc <list[1]>          NA          NA
#>  85: 44e28cf4-f8d5-4cc4-83bc-5a3526465a70 <list[1]>          NA          NA
#>  86: 3275f94f-2624-4643-a033-55bfe4c5ae51 <list[1]>          NA          NA
#>  87: f32cdeef-8970-409d-8e68-c1e00c3363cf <list[1]>          NA          NA
#>  88: f7ac84b8-dfaa-4ae1-a600-36f2909f8e42 <list[1]>          NA          NA
#>  89: b0c55cdf-9144-4c55-9e6c-394319886d50 <list[1]>          NA          NA
#>  90: c492d1d8-e1c5-4cdf-a27f-a02ba698f1d6 <list[1]>          NA          NA
#>  91: 4d3cce21-b584-408b-8b9a-fa26603ad126 <list[1]>          NA          NA
#>  92: adc83873-d050-49cf-96be-eb43ebe24cf9 <list[1]>          NA          NA
#>  93: 93c3b95f-c422-4616-8ca7-20247b4ecfca <list[1]>          NA          NA
#>  94: fe1797a3-de4b-4ee6-afe5-500e8a77c9e2 <list[1]>          NA          NA
#>  95: 929f3d2b-52f5-44a5-bef7-a8e9ce9c47bc <list[1]>          NA          NA
#>  96: b07944d7-9710-43ab-a3b6-11d3ef6f380a <list[1]>          NA          NA
#>  97: f913a359-3503-494e-96cb-bb62993d8780 <list[1]>          NA          NA
#>  98: 52206dd8-da41-4279-90d2-c92ebb87e28d <list[1]>          NA          NA
#>  99: ee1aa9c5-35e5-4b1c-b57b-25b1d7c05a2c <list[1]>          NA          NA
#> 100: e87b6e6b-85eb-4cd4-a158-201aec5a337e <list[1]>          NA          NA
#>                                      keys condition x_domain_x1 x_domain_x2
#>                                    <char>    <list>       <num>       <num>
```
