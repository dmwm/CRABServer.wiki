# Action items and details are tracked as a **[GH project](https://github.com/dmwm/CRABServer/projects/6)**

Here is a link to
 **[Initial requirement list](https://docs.google.com/document/d/140baCLaz5dwDZaasCBBRZLF_3-fd1egBe0gRwtnKtBo/edit?usp=sharing)**
prepared to review our use case with CERN IT Storage people (Dan Van der Ster and Enirco Bocchi)

General ideas for using S3 in CRAB (possibly beyond CRABCache replacement) and notes about S3 use are in **[S3 for CRAB](https://github.com/dmwm/CRABServer/wiki/S3-for-CRAB)**

### Design
1. we create a few buckets called "CRABCacheProd", "CRABCachePreprod" etc.. All objects will have an expiration time of 31 days. Initial size will be 10 TB
1.  we keep the current limit at 120 MB per sandbox
1.  there will be no user quota and we will deprecate the "crab purge" command
1.  we will monitor (at low rate) usage by user and will take actions if needed, but expect that with a large enough storage container the system will self-regulate
1. logs will initially be public **this is convenient, but not good. We should think of something[1]**
1. sandboxes will be kept private
1. when we put in production all objects will need to be private
1.  CRABServer will hold the keys via a Kubernetes secret
1. operators can use something like Ansible Vault to access keys in a safe way for testing/debugging/devel. from  lxplus.
1. eventually it will be good to have all operations done via CRABServer REST API's so we can do via browser using CMSWEB auth.
1.  CRABClient and TaskWorker will ask the REST server for a pre-signed URL whenever they want to upload a file and will then do an HTTP POST (e.g. via curl)
1. DAG_Bootstrap on schedd will find in the TASK DB a pre-signed URL to download the sandbox **[2]**
1. read-only access to non-sensitive files. since those files will be accessible to the full world, it is unclear if we have anything that is safe to expose this way. To be reviews if ad when CERN puts SSO in front of S3.

**[1]** CRABserver, instead of sending a pre-signed URL to the client, could
 fetch the object to memory and serve it to the client. In that case we have CMSWEB
 authentication and username/role validation at hand. Something to be explored, I do not
 think we have examples ready in the code. But there should already API's which do not query Oracle.

**[2]** crabserver or schedd tools can use the account (permanent) keys and do w/o pre-signed URL's. In this case boto client is needed. But while boto is no problem (can be pip-installed on schedd's system python), distributing account private keys on all schedd's is not ideal


