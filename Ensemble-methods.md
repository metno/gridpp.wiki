Downscaling ensembles to high resolution can require a lot of resources and memory. If you have an application where you only need a scalar field from the high resolution ensemble (e.g ensemble mean), then computing the full ensemble first is wasteful.

Gridpp contains several methods that can compute an ensemble statistic without downscaling all members.

## Probability extraction

One example is to extract the fraction of members exceeding a threshold. This can be useful when computing the fraction of members with freezing temperatures and where a quantile mapping is needed in the downscaling from coarse to fine.

In this case we can compute a threshold on each fine scale gridpoints that will give us the freezing point if the nearest neighbour from the coarse field is used.