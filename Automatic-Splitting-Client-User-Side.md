## Naming Conventions

1. For the **probe** stage, probe jobs have a job id of the form `0-[1-9]+`, and are submitted by a DAG named `RunJobs.dag`.
2. In the **processing** stage, jobs have ids `[1-9][0-9]+`, and are contained in `RunJobs0.dag`.
3. Finally, for every **tail** process (numbered *n*, *n*>0), job ids are <code><i>n</i>-[1-9][0-9]+</code>, and are in <code>RunJobs<i>n</i>.dag</code>.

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