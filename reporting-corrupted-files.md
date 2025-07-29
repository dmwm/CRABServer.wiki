CRAB parses failed jobs stdout to identify possible input file corruption and report it so that Rucio can be used to check replicas and possibly invalidate and re-transfer.

 * NOTE: we rely on cmsRun exceptions. cmsRun does not differentiate bad file from error from storage server (local or remote), when reading remote files this is particularly annoying. When there is an error reading a remote file there is no indication of where the file was being read from, only that gloabl redirector was used. cmsRun can not parse root errors and "do different things", best it can do is to throw a generic "error while opening" or "error while reading" and print out the exception text from root.

As of June 2025 this reporting is a multistep process.
Two kind of files are reported:
 - corrupted: a FatalRoot error was raised, usually truncated files, highly reliable. Sometimes we also get "not a root file", also highly reliable
 - suspicious: correct size with bad checksum will end up here, no way to tell from "random network error" on a single job base.

### 1. PostJob
whenever a (HTC) job completes, DAGMAN running on AP (aka scheduler) runs a POST script [PostJob.py](https://github.com/dmwm/CRABServer/blob/master/src/python/TaskWorker/Actions/PostJob.py).
   * first action in PostJob is to examine job exit code via [RetryJob.py](https://github.com/dmwm/CRABServer/blob/master/src/python/TaskWorker/Actions/RetryJob.py)
    * if RetryJob says that job can be retried (e.g. file open/read error), job is retried up to 3 times total. If it still fails it is up to the user to try again. Some jobs are retried tens of times and eventually succeed.

### 2. RetryJob
pseudo-code:python
```
if exitCode in [8020, 8021, 8022, 8028]:
                check_corrupted_file(exitCode)
def check_corrupted_file(exitCode):
  # read all lines from job stdout
  # identify last "successfully opened"
  # find lines between " ----- Begin Fatal Exception" and " ----- End Fatal Exception"
  # if on of those lines has "Fatal Root Error:" flag as corrupted and get the file name from that line
  # if that line does not have a file name, downgrade to suspicious file and use last successfully
  # opened file as file name to report. This decision is based on heuristic.
  # prepare a few line "message" with file name, error, pointers to job and post-job logs (for debugging)
  reportBadInputFile(message)
def report(msg):
  
