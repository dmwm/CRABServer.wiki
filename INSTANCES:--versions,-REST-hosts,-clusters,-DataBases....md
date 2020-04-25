## Concepts and definitions
* CRABServer service is a REST interface to CRAB Oracle Data Base
* CRABServer runs inside CMSWEB framework, so it is part of a given CMSWEB cluster
  * Numerous CMSWEB clusters exist
    * cmsweb.cern.ch  aka main production one
    * cmsweb-testbed.cern.ch aka testbed
    * cmsweb-k8s-testbed.cern.ch supposedly identical to cmsweb-testbed
    * cmsweb-test.cern.ch K8s developemnt (Valentin's playground)
    * cmsweb-test[1-6].cern.ch test (developers') clusters for application developers
      * cmsweb-test2.cern.ch is reserved for CRAB usage
    * private VM's like stefanovm.cern.ch or stefanovm2
* Oracle Data Base has several instances, meaning "different data bases"
   * Production on CMS Production Oracle cluster `cmsr`
   * Preprod  on `devdb11` username: `cmsweb_analysis_preprod`
   * Dev on `devdb11` username: `cmsweb_analysis_dev`
   * private like Stefano's or Diego's private DB's on `devdb11`
* while Oracle DBA's usually refer to `cmsr` or `devdb11` as instances (again)
* CRABClient allows to submit to a given 'CRAB instance' which means a given Data Base instance: global (i.e. production) or preprod or dev etc.
## History and evolving requirements
* CRAB was developed at a time when it was easy to get multipl DB instances, but almost inconceivable to have more than two cmsweb clusters (cmsweb.cern.ch and cmsweb-testbed.cern.ch) therefore
   * one CRABServer REST instance is capable to connect to multiple DataBases, i.e. support multiple DB instances
 * So the DataBase instance (prod/preprod/dev) could not be part of the CRABServer Rest configuration, but it was specified as something that the client (clients of the CRBServer REST are CRABClient and CRABTaskWorker) indicates in the URL (API) used. Which is constructed as `hostname`/crabserver/`dbinstance`/`API`
      * e.g. both these URL's work: https://cmsweb.cern.ch/crabserver/prod/info and https://cmsweb.cern.ch/crabserver/preprod/info
* in the initial design the view was: the CRABClient (i.e. who submits) is only interested in deciding if to submit to the production or preproduction DataBase (or some private test instance) so the CRABClient configuration file accepts the parameter `config.General.instance` and "CRAB" would figure out everything
* in the migration to K8s we have multiple several cmsweb clusters, i.e. multiple REST instances which may e.g. all connect to the same DB instance and want to be able to connect explicitly to one or another such clusters in order to test specific REST instances. 


## Implementation details and configurations as of April 2020

### CRAB

## Changes to better manage current situation



