This page describes CRABServer and CRABClient tests executed on each PR in corresponding GitHub repositories. The way in which CRABServer and CRABClient test are executed is identical, therefore the general approach how testing works will be explained without focusing on one specific repository. All needed files which are used in CRAB testing can be found in [CMSDOCKS Gitlab](https://gitlab.cern.ch/CMSDOCKS/dmwm/-/tree/master/crab_tests) repository.

All test are executed as Docker containers in [DMWM Jenkins](https://cmssdt.cern.ch/dmwm-jenkins/). CRABServer tests configuration can be found at https://cmssdt.cern.ch/dmwm-jenkins/job/DMWM-CRABServer-PR-test/configure while CRABClient at https://cmssdt.cern.ch/dmwm-jenkins/job/DMWM-CRABClient-PR-test/configure. However, you will need to request access rights to view/edit it (you can do that by writing an email to Shahzad). All CRAB builds are kept for 7 days, maximum 50 builds in total. After new PR is created, Jenkins generates a report that has 4 sections: 1) Pylint; 2) Python3 compatibility; 3) Default; 4) Unit tests. Each of this section has an indication whether that test `passed` or `failed`. Below all sections are described in more detailed.

## Pylint tests
#### Pylint configuration
Pylint configuration can be found in [WMCore](https://github.com/dmwm/WMCore/blob/master/standards/.pylintrc) repository. So in case you want to run pylint test on your code before creating PR, use this file.

#### What makes pylint test to fail?
Things in the `pylint` report that are bold are causing PR tests to fail. Function which decides if test failed can be found [here](https://gitlab.cern.ch/CMSDOCKS/dmwm/-/blob/master/jenkins_python/scripts/PullRequestReport.py#L30), while short summary would look like this:
* If pylint report has `warnings` or `errors`, then pylint test fails. However, there is a predefined list of warnings that do not cause pylint test to fail. This list is made of the following warnings: `['0511', '0703', '0613']`;
* If pylint report score is below 8, then pylint test fails;

#### Pylint report in GitHub
Pylint report in GitHub is divided into 3 sections:
1. warnings and errors that must be fixed - these are warnings and errors in pylint report that are in bold and makes pylint test to fail;
2. warnings - these are warnings and errors that that do not make pylint report to fail, i.e. following warnings: `['0511', '0703', '0613']`;
3. comments to review - everything else what pylint report complains about are marked as comments.

## Python3 compatibility tests

## Unit tests
As of now, unit tests are not executed for CRAB code, however, since same code to build the final report is used for WMCore and they do have unit tests executed, we have this section in the report as well. One can notice that this type of test always `pass` the test.


------------------
###### Internal notes, to be reviewed and added if needed
DMWM-PR-unittests, DMWM-WMCore-PR-pylint and DMWM-WMCore-PR-27 all feed their results back to DMWM-WMCore-PR-test, which does a final analysis of the results and decides if your pull request passes or fails.

Besides the pylint check, it also runs a pep8 scan

DMWM-WMCore-pylint3 Analyze code base for python3 issues reported by pylint using a docker container and running this script: https://github.com/dmwm/Docker/blob/master/wmcore_tests/TestScripts/pylint3WMCore.sh Which basically runs this check against the master/HEAD branch:

DMWM-WMCore-PR-test Responsible for testing Pull requests; including mark the PR as pending status using a docker container and running this script: https://github.com/dmwm/Docker/blob/master/jenkins_python/scripts/PullRequestTestBegin.py

then triggering all these other tests: DMWM-PR-unittests, DMWM-WMCore-PR-27, DMWM-WMCore-PR-pylint

and finally aggregating all those results/artifacts and reporting back to the PR using a docker container and running this script: https://github.com/dmwm/Docker/blob/master/jenkins_python/scripts/PullRequestReport.py

In addition to that, it also creates a PEP8 report for all python files that were changed in the PR, e.g.: