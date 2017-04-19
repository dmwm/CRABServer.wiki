Problem:
most jobs have a very long time limit, because users either do not put anything (and so use default of 24h) or set a convervative limit that can make all jobs in the task succeed.
But gWms uses the time limit both to kill jobs (so it is good to be conservative) and to schedule. Using long time for scheduling makes it impossible to fit jobs in the tail of existing pilots, leading to pilot churn and/or underutilization of partially used multicore pilots.

Solution (proposed by Brian) in two steps:

1. introduce two classAds:  see #5463

 - EstimatedWallTimeMins - used for scheduling
 - MaxWallTimeMins - used for killing runaway jobs

