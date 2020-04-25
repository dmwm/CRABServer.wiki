## Concepts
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
* Oracle Data Base has several instances:
   * Production on CMS Production Oracle cluster `cmsr`
   * Preprod  on `devdb11` username: `cmsweb_analysis_preprod`
   * Dev on `devdb11` username: `cmsweb_analysis_dev`
   * private like Stefano's or Diego's private DB's on `devdb11`


