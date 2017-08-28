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
##### TermResults
##### DiseaseResult
##### DiseaseResults
##### InterventionResult
##### InterventionResults



