Problem:
most jobs have a very long time limit, because users either do not put anything (and so use default of 24h) or set a convervative limit that can make all jobs in the task succeed.
But gWms uses the time limit both to kill jobs (so it is good to be conservative) and to schedule. Using long time for scheduling makes it impossible to fit jobs in the tail of existing pilots, leading to pilot churn and/or underutilization of partially used multicore pilots.

Solution (proposed by Brian) in two steps:

1. introduce two classAds:  see https://github.com/dmwm/CRABServer/pull/5463

 - EstimatedWallTimeMins - used for scheduling - initially set to what user request 
 - MaxWallTimeMins - used for killing runaway jobs - set to the same as above for Idle jobs (to be matched) and to user requested limit for other job statuses (i.e. running jobs)

2. introduce a mechanism to automatically tune EstimatedWallTimeMins based on the time it actually takes for jobs to run, using same trick as production:
  - gwmsmon provides running time percentiles for a task
  - a python script gets the new EstimatedWallTimeMins
  - JobRouter in the schedd uses that script to set the classAds for idle jobs. JobRouter scales much better than condor_qedit to massive classAd changing



