To reduce undue load on the scheduler of CRAB3, user splitting should be improved by having CRAB3 split tasks into jobs taking only a single user parameter into account: the desired runtime.  For this purpose, task processing is going to be split into three stages, each corresponding to one or more HTCondor DAGs:

1. A **probe** stage, where one or several splitting probes are used to estimate the event throughput of the user-provided `pset` and arguments.
2. Next is the **processing** stage, or **conventional** stage for all old splitting modes.  Here, all jobs will process the dataset based on the splitting determined by the probe(s).
3. With a strict runtime limit enforced by *CMSSW*, the jobs of the *processing* stage are going to sometimes not finish processing in time and produce incomplete output.  To fully process a dataset, the **tail** stage analyses the FWJRs of the *processing* jobs and submits shorter tail jobs to finish the processing of the dataset.  

# Concept of 2016

Adding automatic splitting started with the processing flow of a task in CRAB3 that is common to all splitting mechanisms so far:

![CRAB processing flow](https://github.com/matz-e/crab-diagrams/blob/master/flow_crab.png)

The part on the schedd was replaced by a DAG with a single probe job, which has an unfilled SubDAG specified as child node.  When the splitting probe finishes, the PostJob of the probe reads the framework job report, calculates the event throughput and uses EventAwareLumiBased splitting to split the task into jobs that are estimated to take a user-specified amount of time:

![CRAB single probe flow](https://github.com/matz-e/crab-diagrams/blob/master/flow_probe.png)

With *optional* tail jobs, splitting adds a 50% buffer to the timing estimate when splitting the task and configures `cmsRun` to stop processing new luminosity sections after the user-specified amount of runtime has passed.  Each processing job has a child SubDAG for tail jobs, which is filled by its PostJob, akin to how the probe, but with only the unprocessed luminosity sections taken into account for the splitting.

Main targets of this implementation:

* Move the schedd load from a majority sub-1hour jobs to longer-running jobs.
* Give the users a better handle on the splitting.  Most splitting parameters are just guessed and sub-optimal.

# Implementation of 2017

Problems of the 2016 setup:

* Only one probe job gives bad splitting estimates for jobs that skim a lot or on data with inhomogeneous events.
* One tail DAG per processing job increases the load on the schedd in a very unreasonable fashion since each DAG requires 16 MB of memory.

Plan to increase the number of probes to 5 and add only a small number <5 of tail DAGs:

![CRAB automatic splitting redone](https://github.com/matz-e/crab-diagrams/blob/master/flow_revamp.png)

Here, the tail DAGs are equivalent what is run so far with DAGMan: a bag of jobs, each with a pre- and postjob.  For the other probe DAG, in addition to the bag of probe job, there is one SubDAG, with a prejob that defers until all probe jobs have run, and then runs the splitting on the dataset and fills the main processing DAG.  In the main processing DAG, several similar steps are chained together: a first tail DAG is filled when, e.g., 50% of the processing jobs have run.  It has a "child" tail DAG, for which the prejob defers execution until all processing jobs have run.

## Naming Conventions

1. For the **probe** stage, probe jobs have a job id of the form `0-[1-9]+`, and are submitted by a DAG named `RunJobs.dag`.
2. In the **processing** stage, jobs have ids `[1-9][0-9]+`, and are contained in `RunJobs0.dag`.
3. Finally, for every **tail** process (numbered *n*, *n*>0), job ids are <code><i>n</i>-[1-9][0-9]+</code>, and are in <code>RunJobs<i>n</i>.dag</code>.

# Configuration Parameters for the TaskWorker

The following lists the parameters for automatic splitting that are used in the code with their default values:
```python
config.TaskWorker.minAutomaticRuntime = 3 * 60 ** 2
config.TaskWorker.numAutomaticProbes = 5
config.TaskWorker.minAutomaticTailSize = 100
config.TaskWorker.minAutomaticTailTriggers = [50, 80, 100]
```
The minimum runtime for a job is considered 3 hours, as per `minAutomaticRuntime`.  The number of splitting probe jobs is controlled by `numAutomaticProbes`.
For tail jobs, if less than `minAutomaticTailSize` processing jobs are present, one tail DAG will be created.  Otherwise, `minAutomaticTailTriggers` lists the percentages of completed processing jobs that trigger the creation of a tail DAG.  With the above, when 50% of the processing jobs have completed, the first tail DAG will start, the next at 80%, and the final at 100%.

Timing of the probe and tail jobs can be controlled via
```python
config.TaskWorker.automaticProbeRuntime = 15 * 60
config.TaskWorker.automaticTailRuntimeMinimum = 45 * 60
config.TaskWorker.automaticTailRuntimeFraction = 0.2
```
The default runtime for the probes is 15 minutes, and either 20% of the user-set processing runtime or 45 minutes for the tails, whichever is longer.

# User-side Configuration Parameters

This is an example client configuration to use the automatic splitting feature:

```python
from CRABClient.UserUtilities import config
config = config()

config.section_("General")
config.General.requestName = 'taskname2'
config.General.instance = 'preprod'
config.General.activity = 'analysistest'

config.section_("JobType")
config.JobType.pluginName = 'Analysis'
config.JobType.psetName = 'step2_L1REPACK_HLT.py'

config.section_("Data")
config.Data.inputDataset = '/JetHT/Run2017B-v1/RAW'
config.Data.splitting = 'Automatic'
config.Data.unitsPerJob = 600

config.section_("Site")
config.Site.storageSite = 'T2_IT_Legnaro'
```

Notice the `config.Data.splitting = 'Automatic'` parameter and `config.Data.unitsPerJob = 600` that indicates the amount of seconds your job will last (`unitsPerJob` is optional).

# FAQ

## Configuration

What should I do if I get the following error:

```
Minimum runtime requirement for automatic splitting is 600 seconds.
```

Please change the `config.Data.unitsPerJob` in your client configuration. The parameter represents the number of seconds the jobs will run and needs to be at least 600 (seconds)

## Processing

### Why can't I resubmit failed jobs?

The data from failed jobs are reprocessed by tail jobs. For bookkeeping reasons, it is not possible to resubmit any job whose id consists of a number only. Tail jobs, e.g., a job with an id `1-3` or `3-2`, can be resubmitted.

### How can I limit how much of a dataset is processed?

The most unambiguous way to do so currently is to specify a `LumiList` using the desired luminosity sections to be processed or using the `runRange` parameter.