The clinical trials search UX code is located at _src/Scripts/NCI/UX/AppModuleSpecific/BasicCTS. This code supports the user interface elements and is a mix of legacy JS and new Typescript. 

## Common
### Other
#### CTAPIFacade
The CTAPIFacade provides a facade to the Clinical Trials API that offers up methods that are tailored to the business rules of the search forms.  The facade is written as a Typescript class.

The CTAPIFacade constructor takes two parameters:
* svc: ClinicalTrialsService - an instance of a ClinicalTrialsService
* isDebug: boolean - a flag indicating if the facade should go into debug mode which adds thesaurus codes to the labels of thesaurus coded items. Default is false and this field is optional.

|method|Form|Field|API Endpoint|
|------|----|-----|-----------|
|getDiseasesForSimpleTypeAhead|Simple|Cancer Type / Keyword |/diseases|
|getMainType|Advanced|Primary Type|/diseases|
|getSubtypes|Advanced|Subtypes|/diseases|
|getStages|Advanced|Stages|/diseases|
|getFindings|Advanced|Side Effects...|/diseases|
|getCountries|Advanced|Location - Country/State/City - Country|/terms|
|searchHospital|Advanced|Location - Hospital/Institution|/terms|
|searchTrialInvestigators|Advanced|Trial Investigators|/terms|
|searchLeadOrg|Advanced|Lead Organizations|/terms|
|searchDrugs|Advanced|Drug/Drug Family|/interventions|
|searchOtherInterventions|Advanced|Other Treatments|/interventions|

#### select2-intervention-initializer
We have implemented our own fetch methods (i.e. CTAPIFacade) to get results back from the CTAPI using native promises.  Most of our Select2 controls do not need to fetch data as the user types; however, the Drug & Other interventions do. 
 Therefore, we cannot use the default AJAX method and therefore must use the Select2 mechanism for implementing data adapters that allow use to create our own ways of fetching data. You can find the base class at https://github.com/select2/select2/blob/master/src/js/select2/data/base.js.

In order to get to the Adapter "classes" you must call a require method that hangs off the $.fn.select2.amd. As that method is asynchronous, we have to wait for it to finish in order to create our "class" definition.  This also means that we cannot define our classes at transpile time, so that file is Javascript instead of Typescript. Additionally, as it is asynchronous, we can only define our "classes" and initialize select2 for the drug & other treatment controls within the require callback. So this file allows us to both define the Adapter class and initialize an instance of the select2 onto an element that uses our adapter. 

The module exports a single function which takes the following parameters:
* $selector - a jQuery selector to attach select2 on
* labelID - the id of the label that will be used to add a aria-labelledby to the autocomplete text box
* dataFunction - the name of the function that will used for select2 to fetch terms for. 

### Enhancements
#### CTSCommonAnalytics
#### Delighters
#### FeedbackForm
#### LiveChat
#### Trial Check

### Plugins

### Components
#### feedback_form

## Search
### Page Classes
* BaseCTSSearchPage - This is the base class for search pages.  It is primarily responsible for fetching the config.
* SimpleCTSSearchPage - This is the page initializer for the Simple (aka Basic) search Page. 
* AdvancedCTSSearchPage - This is the page initializer for the Advanced search page.

### Enhancements
#### Form Setup 
These enhancements are solely focused on wiring up the interactive elements on the search forms.
* CTSBaseFormSetup - This is the base form setup class for the two CTS forms.  It inherits from NCIBaseEnhancements and its job is to get setup the CTAPIFacade for searching.
* SimpleFormSetup - This sets up the simple form/fields.
* CTSBaseDiseaseFormSetup - This serves as a base class for any search forms that have diseases.  This is a hold over from a time when simple & advanced had diseases.  (However, it is nice to have the diseases broken out from a code readability standpoint)
* CTSAdvancedFormSetup - This sets up the advanced form/fields
#### Other
* CTSFieldValidator - This enhancement handles the field validation AND form submission

### Plugins
* jquery.basicctsformtrack - this is a jQuery plugin that attaches analytics events to the search forms. (This is pure Javascript)

## Results

## View

## Print

## Listing
