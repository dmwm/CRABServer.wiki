**Problem**:
most jobs have a very long time limit, because users either do not put anything (and so use default of 24h) or set a convervative limit that can make all jobs in the task succeed.
But gWms uses the time limit both to kill jobs (so it is good to be conservative) and to schedule. Using long time for scheduling makes it impossible to fit jobs in the tail of existing pilots, leading to pilot churn and/or underutilization of partially used multicore pilots.

**Solution** (proposed by Brian) in two steps:

1. Introduce two ClassAds attributes (see https://github.com/dmwm/CRABServer/pull/5463 for implementation):

   - `EstimatedWallTimeMins`: Used for matchmaking of jobs within HTCondor.  This is initially set to the wall time requested by the user.
   - `MaxWallTimeMins`: If the job is idle (to be matched), evaluates to the value of `EstimatedWallTimeMins`.  Otherwise, used by the `condor_schedd` for killing jobs that have gone over the runtime limit and set to the user-requested limit (in CRAB, this defaults to 20 hours).

2. Introduce a mechanism (based on the existing work for WMAgent) to automatically tune `EstimatedWallTimeMins` based on the time it actually takes for jobs to run:
   - `gwmsmon` provides running time percentiles for a task.
   - a python script calculates the new `EstimatedWallTimeMins` as follows:
      - If less than 20 jobs have finished - or the `gwmsmon` query results in errors - do nothing!
      - If at least 20 jobs have finished, take the 95th percentile of the runtime for completed jobs; set estimated run time as `min(95th percentile, user-provided runtime)`.
   - This python script will provide a new configuration for the JobRouter running on the CRAB3 schedd.  The route will update the ClassAds for idle jobs
      - JobRouter scales much better than a cronjob performing `condor_qedit` for CRAB3 jobs.
   - In order to preserve a single autocluster per task, all jobs in a CRAB3 task will get the same value of `EstimatedWallTimeMins`.

As of April 19, Justas has done the work in gwmsmon [1]

Work to do is tracked in:
 - https://its.cern.ch/jira/projects/CMSANOPS/issues/CMSANOPS-24

The links to the source:
 - https://gitlab.cern.ch/CMSSI/SubmissionInfrastructureScripts/blob/crabdev/JobAutoTuner.py
 - https://gitlab.cern.ch/CMSSI/SubmissionInfrastructureScripts/blob/crabdev/JobTimeTuner.py

***

**QUESTIONS**:
1. how do we deal with jobs which run into time limit ? Do we resubmit in post-job with `limit *= 1.5` until we hit 48h ? see https://hypernews.cern.ch/HyperNews/CMS/get/crabDevelopment/2617/1/1.html
1. what happens to jobs killed by pilot reaching end of life before payload does ?

***

**REFERENCES**:

 - original mail thread: https://github.com/dmwm/CRABServer/files/938902/AutoTuningMails.pdf

 - [1] gwmsmon API to use: `http://cms-gwmsmon.cern.ch/analysisview/json/historynew/percentileruntime720/<user>/<task>` works from CERN LAN. Outside CERN need to use `https` and SSO
 - example:
```
https://cms-gwmsmon.cern.ch/analysisview/json/historynew/percentileruntime720/smitra/170411_132805:smitra_crab_DYJets

which returns a json file
{"hits": {"hits": [], "total": 263, "max_score": 0.0}, "_shards": {"successful": 31, "failed": 0, "total": 31}, "took": 40, "aggregations": {"2": {"values": {"5.0": 6.5436111111111126, "25.0": 11.444305555555555, "1.0": 3.5115222222222222, "95.0": 19.811305555555556, "75.0": 16.773194444444446, "99.0": 20.513038888888889, "50.0": 13.365277777777777}}}, "timed_out": false}

in hopefully fixed forever format so that the "values" can be extracted
and one would e.g. pick the 95.0 one (i.e. 19.8 hours)
```

 - gwmsmon : https://github.com/juztas/gwmsmon

 - how this is done in production: https://github.com/CMSCompOps/WmAgentScripts/blob/master/Unified/go_condor.py#L168
 Note:  There, Unified pre-computes the final number - `go_condor.py` is simply converting the Unified data to a JobRouter configuration.  Here, we would be doing the calculation in the script based on the raw data from gwmsmon.

 - Unified prepares this configuration for `go_condor.py` to use: https://cmst2.web.cern.ch/cmst2/unified/equalizor.json 

 - example of output JR rule from `go_condor.py`:
```
    [
        Name = "Set timing requirement to 105";
        set_HasBeenRouted = false;
        set_HasBeenTimingTuned = true;
        GridResource = "condor localhost localhost";
        Requirements = member(target.WMAgent_SubTaskName,
           {
              "/pdmvserv_task_TSG-PhaseIISpring17GS-00002__v1_T_170419_164853_2948/TSG-PhaseIISpring17GS-00002_0"
           }) && ( target.HasBeenTimingTuned isnt true ) && ( target.MaxWallTimeMins <= 105 );
        set_OriginalMaxWallTimeMins = 105;
        TimeTasknames =
           {
              "/pdmvserv_task_TSG-PhaseIISpring17GS-00002__v1_T_170419_164853_2948/TSG-PhaseIISpring17GS-00002_0"
           };
        TargetUniverse = 5
    ] 
```

  - job router used in production is: https://gitlab.cern.ch:8443/ai/it-puppet-module-vocmshtcondor/blob/qa/code/templates/configs/90_prod_overflow.config  and it used the `go_condor.py` indicated above

  - job router for CRAB schedd's is:  https://gitlab.cern.ch:8443/ai/it-puppet-hostgroup-vocmsglidein/blob/master/code/templates/modules/condor/90_cmslpc_jobrouter.config 
or, in new schema, in:  https://gitlab.cern.ch:8443/ai/it-puppet-module-vocmshtcondor/blob/qa/code/templates/configs/90_cmslpc_jobrouter.config which currently uses https://gitlab.cern.ch/CMSSI/SubmissionInfrastructureScripts/blob/master/CMSLPCRoute.py

***
## Brian's solution above did not work
Was tried in Feb 2018, but we need to roll it back since it was resulting in lots of early job kill and restarts, putting load on schedd's and wasting resources.
The problem is that we do not simply run on a vanilla condor pool, where that would have been fine.
Our startd's are managed by glideinWms pilots, which have both a MATCH and a START expression

Some documentation about this can be found in
https://twiki.cern.ch/twiki/bin/view/CMS/GlideinWMSFrontendOpsGWMS
in particular: https://twiki.cern.ch/twiki/bin/view/CMS/GlideinWMSFrontendOpsGWMS#Writing_expressions_match_expr_s

Summarizing what's relevant for our use case:
1. pilots are requested based on the MATCH expression
1. jobs are matched to pilots with the START expression
1. start expression keeps being evaluated when the job is running and if at any moment in time it becomes false, it kicks the job out (which happened to CRAB jobs)

There is a global match+start expression, then there are more for each frontend group, those are ANDed. But currently groups match/start expressions do not involve Time, so we only worry about:
https://gitlab.cern.ch/CMSSI/cmsgwms-frontend-configurations/blob/cern/global/frontend.xml#L20

the relevant parts are, converting a bit in English and taking out stuff added to convert all classAds to same unit (seconds):
```
match_expr : MaxWallTimeMins +10 min < ( GLIDEIN_Max_Walltime-GLIDEIN_Retire_Time_Spread )
start_expr : MaxWallTimeMins < GLIDEIN_ToDie-MyCurrentTime
```
Where:
```
 NAME                      |TYPICAL VALUE|    MEANING
MaxWallTimeMins            | few hours   | what CRAB jobs request in their JDL
GLIDEIN_Max_Walltime       |   2 days    | Max allowed time for the glidein see http://glideinwms.fnal.gov/doc.prd/factory/custom_vars.html#lifetime
GLIDEIN_Retire_Time_Spread |   2 hours   | a random spread to smooth out glideins all ending simultaneously see glidein see http://glideinwms.fnal.gov/doc.prd/factory/custom_vars.html#lifetime
```


`MaxWallTimeMins` is what CRAB jobs request in their JDL
the GLIDEIN_* classAds are defined in
http://glideinwms.fnal.gov/doc.prd/factory/custom_vars.html, but
GLIDEIN_ToDie which is the timestamp (seconds fom Epoch) when pilot will die (see: 
https://www.slideshare.net/igor_sfiligoi/glideinwms-glidein-internals slide 22)
The value of those GLIDEIN_* classAds is dyamically set in the factories and can be queried via commands like this
`condor_status -pool vocms0805 -any -const 'MyType=="glidefactory" && regexp("CMSHTPC_T1_ES_PIC_ce07-multicore", Name)'` being vomcs0805 the CERN_Factory


## Updates from May 2018
need to get back to Questions above:
1. how do we deal with jobs which run into time limit ? 
1. what happens to jobs killed by pilot reaching end of life before payload does ?

Answer to second one is simple : HTC will restart those automatically (was tested)
We are left with the real one:
##  how do we deal with jobs which run into time limit ? 
