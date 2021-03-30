# Action items and details are tracked as a **[GH project](https://github.com/dmwm/CRABServer/projects/6)**

Here is a link to
 **[Initial requirement list](https://docs.google.com/document/d/140baCLaz5dwDZaasCBBRZLF_3-fd1egBe0gRwtnKtBo/edit?usp=sharing)**
prepared to review our use case with CERN IT Storage people (Dan Van der Ster and Enirco Bocchi)

General ideas for using S3 in CRAB (possibly beyond CRABCache replacement) and notes about S3 use are in **[S3 for CRAB](https://github.com/dmwm/CRABServer/wiki/S3-for-CRAB)**

### Design
1. we create a few buckets called "CRABCacheProd", "CRABCachePreprod" etc.. All objects will have an expiration time of 31 days. 
1.  we keep the current limit at 120 MB per sandbox
1.  there will be no user quota and we will deprecate the "crab purge" command
1.  we will monitor (at low rate) usage by user and will take actions if needed, but expect that with a large enough storage container the system will self-regulate
1. All objects will be private
1. CRABServer will hold the keys via a Kubernetes secret
1. operators can use something like Ansible Vault to access keys in a safe way for testing/debugging/devel. from  lxplus.
1. eventually it will be good to have all operations done via CRABServer REST API's so we can do via browser using CMSWEB auth.
1.  CRABClient and TaskWorker will ask the REST server for a pre-signed URL whenever they want to upload a file and will then do an HTTP POST (e.g. via curl)
1. for downloads CRABserver will fetch the object to memory and serve it to the client. So we have CMSWEB
 authentication and username/role validation at hand. 
1. read-only access to non-sensitive files. since those files will be accessible to the full world, it is unclear if we have anything that is safe to expose this way. To be reviews if ad when CERN puts SSO in front of S3.

### Bucket organization
see [S3 guide Organizing Objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-prefixes.html) 

we will have this structure:
```
CRABCacheProd/<username>/sanboxes/<sandboxid>
CRABCacheProd/<username>/<taskname>/[ClientLog.txt|TWLog.txt|DebugFiles.tgz]
```
* sandboxes will be uploaded as before using as name a hash which identify unique tarballs so that CRABClient can check existing sandboxid's to decide if to reuse, or upload new one.
* debugfile tarball is unique to each task and will be uploaded once
* client and taskworker logs are uinique to each task and will be overwritten every time

### OPEN QUESTION
in the old CRABCache the CRABClient always uploads the sandbox, the REST takes on itself to check if it exists already and in case close the http call w/o processing the input file, effectively preventing the uploads.
Do we want to try the same (note that here upload is two steps 1. get http parmas from CRABServer 2. use those to make a POST to S3) ? Or do we delegate to client to check if the upload can be skipped ?
