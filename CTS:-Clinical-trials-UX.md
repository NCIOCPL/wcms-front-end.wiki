The clinical trials search UX code is located at _src/Scripts/NCI/UX/AppModuleSpecific/BasicCTS. This code supports the user interface elements and is a mix of legacy JS and new Typescript. 

## Common
### Other
#### CTAPIFacade
The CTAPIFacade provides a facade to the Clinical Trials API that offers up methods that are tailored to the business rules of the search forms.

|method|description|
|------|-----------|
|getDiseasesForSimpleTypeAhead|Used to power the simple forms type-ahead search.|
|getMainType|Used to power the Primary Cancer Type selection on the advanced form.|
|getSubtypes|Used to get subtypes for advanced form.|
|getStages|Used to get stages on the advanced form.|
|getFindings|Used to get the findings |

### Enhancements
### Components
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
