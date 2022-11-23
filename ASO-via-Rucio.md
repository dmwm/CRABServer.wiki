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

#### Simple (linear) flow

* RUCIO_Transfers.py (RT.py) creates one Rucio container (DBS dataset) for the task if needed
  * like before, new tasks with same config can add to existing dataset
* RT.py creates a new Rucio datasets every 100 files (current config. for DBS blocks in Publisher)
   * may need to port here code which makes smaller datasets if lumi/file is too much large
* RT.py creates Rucio rules as needed to move files from /store/temp/user on running site to /store/user on destination storage
   * a single rule is better for the time the user wants to look things up
* RT.py keeps monitoring rules to check for transfer completion (like now for FTS).
* RT.py removes (declares bad) replica in `/store/temp` and gfal-removes the physical file once transfer is done
* RT.py stores dataset info in transfersdb for each file, so Publisher will know which DBS blocks to create
   * :question: How does Publisher know when a dataset/block is complete ? Blocks must be published in one go, it is not possible to add.
     * solution 1: Publisher lists all datasets for the ACQUIRED files, then uses RucioClient to check for datasets with "complete=True" (not clear if a replica at TEMP RSE is enough to make it complete, in case it will need to do more, but info is there in Rucio)
     * solution 2: RT.py does all the talking with Rucio and somehow flags datasets for Publisher (a new table in CRAB DB ?)

#### Circular flow (resubmissions)

 * job retries/resubmissions for failed jobs are no problem, since this all happens before ASO is called in
 * in a way.. Rucio will try forever to satisfy rules, ASO "will never give up and may never end"
 * in practice nobody wants to wait forever. Also transfer source may disappear (file lost, site down).
 * can not simply resubmit job and create another file with same name, Rucio enforces that replicas of same file are registered with same checksum
 * two-step solution
   1. **now** extend ASO waiting time in PostJob from 24h to 7 days. Give time for user/ops to do domething about stuck rules (even if naive as free quota at destination) and somehow prevent new resubmissions (:question: :grey_question: :question: :thinking: )
   2. **next** make it possible to stick with current flow: replica in `/store/temp/user` is declared bad and removed from rule as a way to signal "stop trying" and jobs is resubmitted which will insert a new replica and things start again.
      * :question: who will "time out" ? RT.py or PostJob ? :thinking: If something goes wrong in RT.py and only PostJob can save the day ? :thinking: 
      * implementing this requires some changes to Rucio authz part, which hopefully are now agreed on and in the pipeline
