## Goal
* removed ( from AdjustSites.py ) ancient, obscure code which
   1. edits Dagman's status file `node_status` (and force us to lock condor logs)
   2. tampers with PostJobs retry count
* preserve following features
  1. CRAB does N retries automatically
  2. After automatic retries are over user see jobs as `failed`
  3. user can trigger resubmission of failed jobs,  which will again be retried automatically up to N times, possibly editing some classAd (site lists, memory, wall time)

## Plan
* leverage HTC's [DAGMAN_PUT_FAILED_JOBS_ON_HOLD](https://htcondor.readthedocs.io/en/latest/admin-manual/configuration-macros.html#DAGMAN_PUT_FAILED_JOBS_ON_HOLD) idea, but do not rely on its implementation which has some current defects (see [#6270](https://github.com/dmwm/CRABServer/issues/6270)) and anyhow does not allow to support 2. in any simple way
* user PreJob.py to submit job on Hold instead. This 
    1. works (and does pretty much the same as "Dagman submits job in hold")
    2. gives us full control

## Design
* Put PostJob in "full control", avoid the resubmission limit in Dagman:
    * Set retries in Dag file to some "absurd high number" like 50
    * PostJob will use exit code = 2 as now to terminate a DAG node, but nodes terminated that way will not be "resubmittable".
    * PostJob will use exit code = 1 as now for errors worth retrying and 0 for success
    * PostJob will keep count of retries and when N is reached submit again by returning 1 but "Signal" the PreJob to hold the newJob

* PreJob will add `hold = "True"` to the submit file when the PostJob tells it to do it
      * In an initial implementation PreJob may simply share the value of N and use mod(retry,N) to decide
* cache_status.py will detect jobs in Hold and report them as "failed" to the user.
* cache_status.py will detect when the DAG has all nodes completed or held and will call it "the end" (this would have been needed also in case we had Dagman place jobs in hold)
* DagmanResubmitter needs to be modified to simply release held jobs,not hold/release the Dagman. It also needs to edit the held jobs classAds as requested.
    * this means that the job will run with ads which may differ from what's in its submit file. This may be confusing. Can we do something ?
* PreScript needs to be modified to make sure that new job classAds from previous step are persisted in submit file for resubmissions.



