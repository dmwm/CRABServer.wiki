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

![CRAB automatic splitting redone](https://github.com/matz-e/crab-diagrams/blob/master/flow_revamp.png)

# Configuration Parameters for the TaskWorker

# User-side Configuration Parameters