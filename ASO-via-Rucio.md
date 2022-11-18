# ASO via Rucio

## Recap here architecture/design of how we do things when using Rucio as Asynchronous StageOut tool.


### Changes to code are minimized and kept to "specific places"

* adapt [StageoutCheck.py](https://github.com/dmwm/CRABServer/blob/master/src/python/TaskWorker/Actions/StageoutCheck.py) : [#6172](https://github.com/dmwm/CRABServer/issues/6172) [#5978](https://github.com/dmwm/CRABServer/issues/5978)
* no change to jobs, job wrapper, cmscp. But fallback direct stageout will be disabled.
* same PostJob for Rucio or FTS stageout (small changes from the no-Rucio era)
* in [task_process](https://github.com/dmwm/CRABServer/blob/master/scripts/task_process/task_proc_wrapper.sh) replace call to `FTS_Transfer.py` with `RUCIO_Transfers.py`
* Publisher needs quite several changes : [#7223](https://github.com/dmwm/CRABServer/issues/7223)
* REST needs changes (store additional info like Rucio dataset names)

### Design

* RUCIO_Transfers.py (RT.py) creates one Rucio container (DBS dataset) for the task if needed
  * like before, new tasks with same config can add to existing dataset
* RT.py creates a new Rucio datasets every 100 files (current config. for DBS blocks in Publisher)
   * may need to port here code which makes smaller datasets if lumi/file is too much large
* RT.py creates Rucio rules as needed to move files from /store/temp/user on running site to /store/user on destination storage
   * a single rule is better for the time the user wants to look things up
* RT.py stores dataset info in transfersdb for each file, so Publisher will know which DBS blocks to create
   * :question: How does Publisher know when a dataset/block is complete ? Blocks must be published in one go, it is not possible to add.
