### Automatic stageout of tape data

The idea is to allow users to access data on tape. Once the user submit a task we put it in the STAGING state. DDM then queries for dataset to be staged out from tape, and once the dataset is available we automatically resume the user's task submitting the jobs. More in details:

1. In the DBS data discovery step the TaskWorker will detect that a dataset is only present in some TAPE locations, and instead of failing the task as we do now it will put the task in a state called STAGING.

Code references:
* Where we detect that a datased has only disk locations is here: https://github.com/dmwm/CRABServer/blob/master/src/python/TaskWorker/Actions/DBSDataDiscovery.py#L127-L128
    keepOnlyDisk can be renamed and return both disk and tape locations
* If only tape locations are present change the task status using some comde similar to the DagmanSubmitter one: https://github.com/dmwm/CRABServer/blob/master/src/python/TaskWorker/Actions/DagmanSubmitter.py#L422-L428

1.1 Maybe we don't want to stage all the dataset but only some that are good. This can be controlled via a list of regular expression that are configured in a TaskWorker parameter (and maybe even downloaded from a file)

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
* User will need to perform a periodic crab status. Otherwise his proxy might expire and he won't be able to submit the task again.
* We should put a lifetime for tasks in STAGING
* We should use blocks and not ds and we should do this after the splitting to take into account the lumi mask
* We should wait for all the blocks before releasing the task