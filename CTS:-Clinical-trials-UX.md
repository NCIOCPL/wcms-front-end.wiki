The clinical trials search UX code is located at _src/Scripts/NCI/UX/AppModuleSpecific/BasicCTS. This code supports the user interface elements and is a mix of legacy JS and new Typescript. 

## Search
### Page Classes
* BaseCTSSearchPage - This is the base class for search pages.  It is primarily responsible for fetching the config.
* SimpleCTSSearchPage - This is the page initializer for the Simple (aka Basic) search Page. 
* AdvancedCTSSearchPage - This is the page initializer for the Advanced search page.

### Enhancements
#### Form Setup 
##### CTSBaseFormSetup
This is the base form setup class (Enhancement) for the two CTS forms.  Its job is to get setup the CTAPIFacade for searching.
##### SimpleFormSetup
This sets up the simple form/fields.
##### CTSBaseDiseaseFormSetup
This serves as a base class for any search forms that have diseases.  This is a hold over from a time when simple & advanced had diseases.  (However, it is nice to have the diseases broken out from a code readability standpoint)
##### CTSAdvancedFormSetup
This sets up the advanced form/fields
#### CTSFieldValidator
This enhancement handles the field validation AND form submission

## Results

## View

## Print

## Listing

## Common
