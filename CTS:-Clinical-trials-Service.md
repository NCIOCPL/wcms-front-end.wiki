The Clinical Trials Search JavaScript is located in two separate places:
* _src/Scripts/NCI/Services/clinical-trials - a service wrapper around the [NCI Clinical Trials API|https://clinicaltrialsapi.cancer.gov] service.
* _src/Scripts/NCI/UX/AppModuleSpecific/BasicCTS - the UI code supporting the server side searching application

## Clinical-trials Service
### Exported Classes and Interfaces
#### CTAPIConnection
Interface for clinical trials API connections

|method|description|
|------|-----------|
|getRequest|Gets a request from the API. An implementing class would handle the actual preparing the web request and handling the response as part of its logic.|

#### ClinicalTrialsService
This is the interface for any implementations of a service wrapper around the methods of the CTAPI service.  Currently (8/2017) this only contains those methods needed by the UI and does not have any trial searching methods.

|method|description|
|------|-----------|
|getTerms|Gets terms from the /terms endpoint|
|getInterventions|Gets interventions from the /interventions endpoint|
|getDiseases|Gets diseases from the /diseases endpoint|

#### ClinicalTrialsServiceFactory
This is a static class that acts as a ClinicalTrialsService locator and is used to get an instance of the service.

|method|description|
|------|-----------|
|create|Gets an instance of the version specific, concrete implementation of a ClinicalTrialsService. This defaults to version 1 of the API|

#### Models
##### TermResult
A single result from the /terms endpoint

|member|type|description|
|------|----|-----------|
|termKey|string|The unique key of this term|
|term|string|The label of the term|
|count|number|The number of occurrences of this term in the trial data|
|codes|string[]|This is (somewhat) obsolete as terms that had codes that we want have been moved to other endpoints|
 
##### TermResults
A class representing the response from the /terms endpoint

|member|type|description|
|------|----|-----------|
|total|number|The total number of results available from the API for the query. (not all will be returned)|
|terms|TermResult[]|The results of the query.|

##### DiseaseResult
A single menu item result from the /diseases endpoint

|member|type|description|
|------|----|-----------|
|name|string|Label of the menu item|
|codes|string[]|One or more thesaurus concept IDs|
|parentDiseaseID|string|The parent menu item of this concept|
|menu|string|The menu this item belongs to (Technically, this can be more than one...)|

##### DiseaseResults
A class representing the response from the /diseases endpoint

|member|type|description|
|------|----|-----------|
|total|number|The total number of results available from the API for the query. (currently not available)|
|terms|DiseaseResult[]|The results of the query.|


##### InterventionResult
A single result from the /interventions endpoint

|member|type|description|
|------|----|-----------|
|name|string|Label of the intervention|
|codes|string[]|One or more thesaurus concept IDs|
|synonyms|string[]|Zero or more alternate names for this intervention|
|category|string|The "bucket" this intervention fits into (Agent, Agent Category, or Other)|
|type|string|The intervention_type for this intervention as coded on the trial.|

##### InterventionResults
A class representing the response from the /interventions endpoint

|member|type|description|
|------|----|-----------|
|total|number|The total number of results available from the API for the query. (currently not available)|
|terms|InterventionResult[]|The results of the query.|



