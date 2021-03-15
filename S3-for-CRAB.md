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

####   Note about python2 on SL7

There is a problem on py2 on sl7 with certificate validation, so we will stay with `verify=False` when creating boto client until we move to python3. Example:
```
$ # prepare a file with the secrets:
$ cat credentials
[default]
aws_access_key_id = <put you key here without “ ” >
aws_secret_access_key = <access key>
$ export AWS_SHARED_CREDENTIALS_FILE=credentials
```
Then in python
```
import boto3
endpoint='https://s3.cern.ch'
conn = boto3.client('s3', endpoint_url=endpoint, verify=False)
```

## Permissions/Protections
AWS has a sophisticated [Identity and Access Management](https://aws.amazon.com/iam/) tool. But CERN implementation has nothing like that at the moment. We only have:
* public objects, they are so public that not even CERN SSO will be required to access
* private obejcts, they are so private that the master keys are needed
* And for anything else, there's pre-signed URLs

## Contact and Support
CERN IT Storage group has opened a dedicated [Mattermost channel](https://mattermost.web.cern.ch/it-dep/channels/crabcache-migration-to-s3) for us

A few useful links :
* https://boto3.amazonaws.com/v1/documentation/api/1.9.185/guide/s3-presigned-urls.html
* https://pypi.org/project/boto/ there is 2.7 support
* https://docs.ceph.com/en/latest/radosgw/s3/

## CRABCache replacement
Here is a link to
###  [Initial requirement list](https://docs.google.com/document/d/140baCLaz5dwDZaasCBBRZLF_3-fd1egBe0gRwtnKtBo/edit?usp=sharing)
prepared to review our use case with CERN IT Storage people (Dan Van der Ster and Enirco Bocchi)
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

**[2]** crabserver or schedd tools can use the account (permanent) keys and do w/o pre-signed URL's. In this case boto client is needed. But while boto is no problem (can be pip-installed on schedd's system python), distributing account private keys on all schedd's is not ideal

### * CRABCache replacement is now  a GH project: https://github.com/dmwm/CRABServer/projects/6
    -16vN80yso/edit?usp=sharing

### Pending actions not captured in GH issues yet:

 * Stefano: create crabserver API to get URL from file (GH .....)
 * Daina : work with Imran to put account keys into K8s secrets
 * Daina :  replace current crabCache upload inside CRABClient with curl  https://github.com/dmwm/CRABClient/issues/4971
 * Prajesh : test the possibility of increasing container size w/o loosing content while we are using it (better if with no downtime, but we can have downtimes if neeeded)
  