### Automatic stageout of tape data

The idea is to allow users to access data on tape. Once the user submit a task we put it in the STAGING state. DDM then queries for dataset to be staged out from tape, and once the dataset is available we automatically resume the user's task submitting the jobs.

See presentations from Dynamo and CRAB at Fall 2017 C&O week:


After the C&O week, Marco, Stefano and Yutaro met (16/11/2017) and came up with a design:

1.  We request staging by list of blocks (in the same dataset)

1. * 2. Which credential can CRAB use to write to Registry
1. *    1. Same as for SiteDB and CMSWEB
1. * 1. How should we handle REST failures if any 
1. *    1. Retry up to 5 time with exponential backoff
1. * 1. We want a handshake from Dynamo
1. *    1. OK I will stage + Request ID for polling
1. *    2. NO I can(will) not stage + Reason
1. Then we want to poll for progress
   1. Typically once/day
   2. Dynamo say: yes
   3. Or Dyname say : Can not do it / Failed + Reason
1. When this is all closed we stop bugging Dynamo about this block/dataset and turn the CRAB task into a normal one Then we poll. Which URL ?
   1. Staged
   2. Not staged + Reason
1. Need a way for CRAB to cancel a pending request
   1. Kill reques ID…
   2. Dynamo will say OK, or we try again

Dynamo will say OK, or we try again




More in details:

1. In the DBS data discovery step the TaskWorker will detect that a dataset is only present in some TAPE locations, and instead of failing the task as we do now it will put the task in a state called STAGING.

Code references:
* Where we detect that a datased has only disk locations is here: https://github.com/dmwm/CRABServer/blob/master/src/python/TaskWorker/Actions/DBSDataDiscovery.py#L127-L128
    keepOnlyDisk can be renamed and return both disk and tape locations
* If only tape locations are present change the task status using some comde similar to the DagmanSubmitter one: https://github.com/dmwm/CRABServer/blob/master/src/python/TaskWorker/Actions/DagmanSubmitter.py#L422-L428

PS Maybe we don't want to stage all the dataset but only some that are good. This can be controlled via a list of regular expression that are configured in a TaskWorker parameter (and maybe even downloaded from a file)

Code references:
* The download of the file can be performed using https://github.com/dmwm/CRABClient/blob/master/src/python/CRABClient/UserUtilities.py#L148 and it can be part of the TaskWorker configuration file (e.g.: self.TaskWorker.allowedStagetDataset=getDataFromURL("http://someurl"))


2. CRABServer will provide an API to return all the tasks that are in STAGING state and all the associated datasets. The format will be a json, and it will be a list of dictionaries, where each of those dictionary contains the taskname and the dataset. Taskname will be unique, but more than one taskname can access the same dataset, e.g.:
[
    {"taskname" : "taskname1", "dataset" : "dataset1"},
    {"taskname" : "taskname3", "dataset" : "dataset3"},
    {"taskname" : "taskname7", "dataset" : "dataset3"}
]

DDM will use this query to get the list of dataset that needs to be staged out

Code references:
* Need to add a new resource here https://github.com/dmwm/CRABServer/blob/master/src/python/CRABInterface/RESTBaseAPI.py#L56-L63 for ddm


3. TaskWorker itself will query the above API in a recurring action. It will iterate over the list of dataset and it will look for dataset disk location. If any disk location is found for that dataset it will put the task back to NEW so that the TaskWorker will submit the task.

Some footnotes:
* User will need to perform a periodic crab status. Otherwise his proxy might expire and he won't be able to submit the task again. **NOTEBYSB** maybe "he will need to submit the task again" ? We need to make sure that expired proxy lead to clear error message, that's all.
* We should put a lifetime for tasks in STAGING
* We should use blocks and not ds and we should do this after the splitting to take into account the lumi mask **NOTEBYSB** we should start with full datasets, that will address use cases from ECOM17 like AOD, miniAOD etc. But in general for things like RAW we should support staging of only a few blocks of a dataset, this could be dealt with using run ranges and/or lumimask.
* We should wait for all the blocks before releasing the task **NOTEBYSB** "all the blocks needed by that task"