## Goal
* remove ( from AdjustSites.py ) ancient, obscure code which
   1. edits Dagman's status file `node_status` (and force us to lock condor logs)
   2. edits DAG file changing retry numbers
* preserve following features
  1. CRAB does `MaxRetry` retries automatically
  2. After automatic retries are over, user see jobs as `failed`
  3. user can trigger resubmission of `failed` jobs,  which will again be retried automatically up to `MaxRetry` times, possibly editing some classAd (site lists, memory, wall time)

## Plan
* leverage HTC's [DAGMAN_PUT_FAILED_JOBS_ON_HOLD](https://htcondor.readthedocs.io/en/latest/admin-manual/configuration-macros.html#DAGMAN_PUT_FAILED_JOBS_ON_HOLD) idea, but do not rely on its implementation which has some current defects (see [#6270](https://github.com/dmwm/CRABServer/issues/6270)) and anyhow does not allow to support feature **iii.** above in any simple way
* user PreJob.py to submit job on Hold instead. This 
    1. works (and does pretty much the same as "Dagman submits job in hold")
    2. gives us full control

In a way,currentlyt PostJob decides if to retry a job or make Dagman fail the node leaving to the user to trigger node resubmission via Dagman kill/edit/restart trick. In the new modes PostJob will always let Dagman retry the node, but if the error is "serious" or the limit of automatic retries has been reached, the new job will stay in Hold.

Sort of nicely aligns with HTCondor definition of Hold jobs as "a job which HTC (CRAB in our case) will not run anymore, up to the user to ask for this"

## Design
See [CRAB Doc](https://cmscrab.docs.cern.ch/crab-design/how-are-crab-dags-controlled.html) for information about current DAGs handling

* Put PostJob in "full control", avoid the resubmission limit in Dagman:
    * Set retries in Dag file to some "absurd high number" like 100
    * PostJob will use exit code = 2 as now to terminate a DAG node, but nodes terminated that way will not be resubmittable.
    * PostJob will use exit code = 1 as now for errors worth retrying and 0 for success
    * PostJob will keep count of retries and when `MaxRetry` is reached submit again by returning 1 but "signal" the PreJob to hold the newJob

* PreJob will add `hold = "True"` to the submit file when the PostJob tells it to do it
    * In an initial implementation PreJob may simply share the value of `MaxRetry` and use `mod(retry,MaxRetry)` to decide
* cache_status.py will detect jobs in Hold and report them as "failed" to the user.
* cache_status.py will detect when the DAG has all nodes completed or held and will call it "the end" (this would have been needed also in case we had Dagman place jobs in hold)
* DagmanResubmitter needs to be modified to simply release held jobs,not hold/release the Dagman. It also needs to edit the held jobs classAds as requested.
    * this means that the job will run with ads which may differ from what's in its submit file. This may be confusing. Can we do something ?
* PreJob needs to be modified to make sure that new job classAds from previous step are persisted in submit file for resubmissions.
* PreJob can be simplified because it does not need to edit submit ads anymore, simply reuse those from last job execution possibly adding `hold` if PostJob asks for it
* all the code which currently deals with retry counting and actions will need review and change
* remove from current [PeriodicRemove(Reason)](https://github.com/dmwm/CRABServer/blob/a5a3c69c3da267cab874425d8ece252f42e427be/src/python/TaskWorker/Actions/DagmanCreator.py#L486-L512) sending of a `condor_rm` when a job has been in Hold for 7 minutes !!
      * Beware, There are edge cases where we currently rely on automatic removal of held jobs like in [DagmanSubmitter/duplicateCheck](https://github.com/dmwm/CRABServer/blob/d09188e2f1ee49971bfc9d150a3134ffe9e533b1/src/python/TaskWorker/Actions/DagmanSubmitter.py#L360-L362)

## Open issues
* how do we enforce a limit on job retries ? Do it in the PostJob by returning 2 and in that case user can only go for crab recovery ? 
* how will this work for automatic splitting ?
* what happens to the current behavior when all jobs are completed of failed ? Currently dagman shuts down and writes a rescue file which will be used by a subsequent `crab resubmit` to let user retry failed jobs until task lifetime (a month) is reached. From user POV there is no difference between "dagman is running and some jobs have failed" and "dagman has stopped and some jobs have failed". But do we really want to keep jobs in `Hold` after there are no more nodes to run in the DAG ? For a month ? Do we "forbid" resubmission once all jobs are completed or held and users go for a crab recovery instead ?




