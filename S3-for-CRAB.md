#  Using CERN S3 for CRAB
This is a high level descriptions of the plan for integrating CERN S3 storage service into CRAB
Detailed code changes are addressed in GH issues starting with
* [Replacement of Crabcache service with S3 (server side)](https://github.com/dmwm/CRABServer/blob/master/src/script/Deployment/Publisher/PublisherConfig.py)
* [Use of new S3-based Crabcache in CRABClient](https://github.com/dmwm/CRABClient/issues/4971)

Initially we will use S3 to replace CRABCache. Later on we can look into extending use to store and server all logs which are now accessed on schedd's via htttp. Other uses may come up later.

## Generalities

[S3](http://cephdocs.s3-website.cern.ch) allows to create a storage container via OpenStack (size to be negotiated with CERN of course,
 but several TB's are a no issue). This storage is part of CEPH and I/O is limited since there is
 some kind of gateway. It is not like EOS where the server runs on the same host which has the disks, so they can provide GB/s (Dan VanDerSteer said). Access to this storage is via the same interface as Amazon Web Services S3 (or course).

When we create the container we get a set of keys that we need to keep secret. Using those we can create buckets in the container and manage objects (files) in there. Key holder can decide if a bucket (or an object in a bucket) is public or private. Key holder can also create pre-signed URL's with an expiration time to make it easy for clients to e.g upload objects to a bucket.

Objects can be stored as /dir1/dir2/../filename and those dirs can be used to list and count things, so we can keep track of use.

More details and how-to's tailored for our case in [this](https://docs.google.com/document/d/1U8IJzS8WskUAaGU1A0n-QcH6FpZXM2iqz-16vN80yso/edit?usp=sharing) document from Prajesh

We decided to use S3 via the `boto3` python client, available both on py2 and py3 on SL7. There are already rpms' for this in cmsdist/comp and it also comes as a dependency of Rucio client.

There is a problem on py2 on sl7 with certificate validation, so we will stay with `validation=False` when creating boto client until we move to python3.

## Permissions/Protections
AWS has a sophisticated [Identity and Access Management](https://aws.amazon.com/iam/) tool. But CERN implementation has nothing like that at the moment. We only have:
* public objects, so public that not even CERN SSO will be required
* private obejcts, so private that the master keys are needed
* And for anything else, there's pre-signed URLs

## Contact and Support
CERN IT Storage group has opened a dedicated [Mattermost channel](https://mattermost.web.cern.ch/it-dep/channels/crabcache-migration-to-s3) for us

A few useful links :
* https://boto3.amazonaws.com/v1/documentation/api/1.9.185/guide/s3-presigned-urls.html
* https://pypi.org/project/boto/ there is 2.7 support
* https://docs.ceph.com/en/latest/radosgw/s3/

## CRABCache replacement
###  [Initial requirement list](https://docs.google.com/document/d/140baCLaz5dwDZaasCBBRZLF_3-fd1egBe0gRwtnKtBo/edit?usp=sharing)
### Design
1. we create a bucket called "CRABCache" . All objects will have an expiration time of 31 days. Initial size will be 10 TB
1.  we keep the current limit at 120 MB per sandbox
1.  there will be no user quota and we will deprecate the "crab purge" command
1.  we will monitor (at low rate) usage by user and will take actions if needed, but expect that with a large enough storage container the system will self-regulate
1. logs will initially be public **this is convenient, but not good. We should think of something[1]**
1. sandboxes will be kept private
1.  CRABServer will hold the keys via a Kubernetes secret
1.  CRABClient and TaskWorker will ask the REST server for a pre-signed URL whenever they want to upload a file and will then do an HTTP POST (e.g. via curl)
1. DAG_Bootstrap on schedd will find in the TASK DB a pre-signed URL to download the sandbox **[2]**
1. read-only access to non-sensitive files, where we may like to free the client from the need to talk to CRABSERVER. We could generate a pre-signed URL which does not expire (10y life time) which as simple as http://crabcache.s3.cern.ch/somefilename. But since those files will be accessible to the full world, it is unclear if we have anything that is safe to expose this way. To be reviews if ad when CERN puts SSO in front of S3.

**[1]** CRABserver, instead of sending a pre-signed URL to the client, could
 fetch the object to memory and serve it to the client. In that case we have CMSWEB
 authentication and username/role validation at hand. Something to be explored, I do not
 think we have examples ready in the code. But there should already API's which do not query Oracle.

**[2]** crabserver or schedd tools can use the account (permanent) keys and do w/o pre-signed URL's. In this case boto client is needed. But while boto is no problem (can be pip-installed on schedd's system python) distributing account private keys on all schedd's is not ideal

### Details
 we have a few use cases:
1. actions which require authentication (upload, download private user file)  this will happen by asking CRABSERVER (cmsweb authentication) and getting a pre-signed URL with a short expiration time (10 min e.g.). The request to crabserver will be a GET with the file name as argument.
1. crabserver or schedd tools can use the account (permanent) keys and do w/o pre-signed URL's. In this case boto client is needed.
1. read-only access to non-sensitive files, where we may like to free the client from the need to talk to CRABSERVER. We could generate a pre-signed URL which does not expire (10y life time) which as simple as http://crabcache.s3.cern.ch/somefilename

### Pending actions not captured in GH issue:
* CRABCache replacement:
     Now a GH project: https://github.com/dmwm/CRABServer/projects/6
    -16vN80yso/edit?usp=sharing
         ACTIONS:
            * Stefano will create crabserver API to get URL from file (GH .....)
            * Daina will work with Imran to put account keys into K8s secrets
            * Daina will replace current crabCache upload inside CRABClient with curl
                 https://github.com/dmwm/CRABClient/issues/4971
            * Prajesh will test the possibility of increasing container size w/o loosing content
               while we are using it (better if with no downtime, but we can have downtimes if neeeded)
     * we have a few use cases:
           1. actions which require authentication (upload, download private user file)
             this will happen by asking CRABSERVER (cmsweb authentication) and getting a
             pre-signed URL with a short expiration time (10 min e.g.). The request to
             crabserver will be a GET with the file name as argument.
           2. crabserver or schedd tools can use the account (permanent) keys and do w/o
               pre-signed URL's. In this case boto client is needed.
           3. read-only access to non-sensitive files, where we may like to free the client
             from the need to talk to CRABSERVER. We could generate a pre-signed URL which
             does not expire (10y life time) which as simple as http://bucket1.s3.cern.ch/somefilename
           4. We could also create a PUBLIC bucket in OpenStack , we need to find what this
             means in terms of read-only, read/write etc. . It is then possible to move
             a file from one bucket to another. If we can have a bucket where only CRAB can write
             but everybody can read by file name (even if this only behind CERN SSO so currently
             via web-browser, not script), it will be useful. In AWS it is also possible to
             make a single file public within a private bucket. If this is possible also at
             CERN we do not need an extra bucket, simply toggle the flag.

       We need 1. We need boto But boto2/3 are already in our rpm's as dependencies of Rucio
        client (via pip install). No problem !
       We need 2. All fine
       We need 3. and it is done and easy.  **Prajesh will verify that we can do with boto3 or
         even if we can do w/o pre-signed URL**

       It is not clear if we have an use for a public bucket (4.) since we need the simple
        url as first thing anyhow, but maybe once this is all done we can add a public
        bucket where to send all logs that now waste space on schedd disks.

     * ACTION: WE NEED TO FIND A PLACE FOR THIS PLAN. GH issue ? GH project ? GH Wiki ? Twiki ?
         Will try a GH Wiki as a start. On Stefano