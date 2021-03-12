* CRABCache replacement:
     Now a GH project: https://github.com/dmwm/CRABServer/projects/6
     * Prajesh tested boto (AWS S3 python client) and looked into presigned URL's as
        we discussed with CERN IT people. He's got a first test bucket from CERN and
        started to put his hands into the CERN management tools, also wrote initial documentation.
     * Prajesh looked into pre-signed URL's : he found out how to create use via boto
         (updated in google doc). Turned out that CERN S3 is a bit different from AWS S3
         and documentation is not good or missing, so this takes time.
         Anyhow he has a simple way to do with boto3. We had some problems to make boto3
         client works, but Dan VaDerSteer helped us to trace them to a bug in RH7 certificates
         bundle that will not be fixed. Anyhow things work with python3 or CC8 out of the box,
         and for SL7/CC7 we have the workaround to initialize boto client with verify=False.
         We now have a dedicated Mattermost channel for comunication with CERN IT experts on this
           https://mattermost.web.cern.ch/it-dep/channels/crabcache-migration-to-s3
     * Prajesh's google doc now has working examples for all we need !
          https://docs.google.com/document/d/1U8IJzS8WskUAaGU1A0n-QcH6FpZXM2iqz-16vN80yso/edit?usp=sharing
         ACTIONS:
            * Stefano will create crabserver API to get URL from file (GH .....)
            * Prajesh will then add in that API the code to actually create the URL
            * Daina will work with Imran to put account keys into K8s secrets
            * Daina will replace current crabCache upload inside CRABClient with curl
                 https://github.com/dmwm/CRABClient/issues/4971
            * we should aim to deprecate "crab purge" command and have a large enough
               bucket in S3 that periodic object expiration will keep size under control
               w/o any need for users to remove their file
            * we also will not have a quota per user in the bucket. In case at some point
               we can add monitoring of used space by user and send warning or whatever.
               At worst we get a bigger storage container.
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