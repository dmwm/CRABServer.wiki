# Action items and details are tracked as a **[GH project](https://github.com/dmwm/CRABServer/projects/6)**

Here is a link to
 **[Initial requirement list](https://docs.google.com/document/d/140baCLaz5dwDZaasCBBRZLF_3-fd1egBe0gRwtnKtBo/edit?usp=sharing)**
prepared to review our use case with CERN IT Storage people (Dan Van der Ster and Enirco Bocchi)

General ideas for using S3 in CRAB (possibly beyond CRABCache replacement) and notes about S3 use are in **[S3 for CRAB](https://github.com/dmwm/CRABServer/wiki/S3-for-CRAB)**

## **TO DO**
* Need to think carefully about how we will switch this production and make sure there's needed hooks to do it gradually and transparently
* debug files are currently saved "like a sandbox" with horrible hash etc. Shall we keep, or take this change to move to a humnaly named, task-specific, file ? They are currently uploaded before task name is available, so it takes a bit of work to change.
Decided to keep as it was. Too dangerous to have a race with TW. To make access easier can possibly add a call after task was submitted to copy the object to a different S3 one [hint](https://stackoverflow.com/questions/32501995/boto3-s3-renaming-an-object-using-copy-object), or simply upload again as a debugiles object

### Design
1. we create a few buckets called "CRABCacheProd", "CRABCachePreprod" etc.. All objects will have an expiration time of 31 days. 
     * Each CRABServer REST instance (host) will point to one such bucket, selected via the `mode` switch in [RESTConfig json](https://gitlab.cern.ch/crab3/CRAB3ServerConfig/blob/master/cmsweb-rest-config.json)
1.  we keep the current limit at 120 MB per sandbox
1.  there will be no user quota and we will deprecate the "crab purge" command
1.  we will monitor (at low rate) usage by user and will take actions if needed, but expect that with a large enough storage container the system will self-regulate
1. All objects will be private
1. CRABServer will hold the keys via a Kubernetes secret
1. operators can use something like Ansible Vault to access keys in a safe way for testing/debugging/devel. from  lxplus.
1. All operations will be done via CRABServer REST API's so we can do via browser using CMSWEB auth.
1.  CRABClient and TaskWorker will ask the REST server for a pre-signed URL whenever they want to upload a file and will then do an HTTP POST (e.g. via curl)
1. Downloads will also be done via  CRABServer REST API's so we have CMSWEB  authentication and username/role validation at hand.
1. We will support two kind of file access:
   1. "retrieve" : CRABServer will fetch the object to memory and serve it to the client
   1. "download" : CRABServer will return to the client a PreSigned URL to fetch the file
1. download PreSignedUrl will have a short expiration for sandboxes (and only handed to owner or operators)
1. download PreSignedUrls for logs can have last 1 month and shared around by users as they see fit.
1. read-only access to non-sensitive files. since those files will be accessible to the full world, it is unclear if we have anything that is safe to expose this way. To be reviews if ad when CERN puts SSO in front of S3.


### Bucket organization
see [S3 guide Organizing Objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-prefixes.html) 

we will have this structure:
```
CRABCacheProd/<username>/sanboxes/<sandboxid>
CRABCacheProd/<username>/<taskname>/[ClientLog.txt|TWLog.txt|DebugFiles.tgz]
```
* sandboxes will be uploaded as before using as name a hash which identify unique tarballs. CRABServer REST will check if it exists already in the bucket before handing a PreSignedURL to the Client so that useless uploads can be skipped (as it happens now)
* debugfile tarball is unique to each task and will be uploaded once
* client and taskworker logs are uinique to each task and will be overwritten every time

## Implementation
https://github.com/dmwm/CRABServer/blob/463664e65a7762acb989ae98feb80ef01aebd71e/src/python/CRABInterface/RESTCache.py#L30-L71

## Utility functions
https://github.com/dmwm/CRABServer/blob/463664e65a7762acb989ae98feb80ef01aebd71e/src/python/ServerUtilities.py#L596-L608
