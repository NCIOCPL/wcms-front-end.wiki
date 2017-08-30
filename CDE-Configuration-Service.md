The CDE configuration service is used to retrieve environment-specific JavaScript configuration values for the content delivery engine (CDE). This allows configuration settings to be specified at runtime rather than being baked into the JavaScript at build-time. 

The code is located at /_src/Scripts/NCI/Services/cde-configuration-service. 

## Classes & files
### CDEConfigurationService 
Interface for retrieving environment-specific JavaScript configuration values.

|method|description|
|------|-----------|
|getConfiguration|Gets the runtime configuration options for the current runtime environment (eg. A service URL specific to the lower tiers).|

### CDERuntimeConfig
Concrete implementation of CDEConfigurationService.

|method|description|
|------|-----------|
|getConfiguration|Checks that the current hostname matches one found in the config, and if so, overrides configuration values for that hostname.|

### cde-config.d.ts
Typescript [declaration file](https://www.typescriptlang.org/docs/handbook/declaration-files/introduction.html) for the CDEConfig module. The actual CDEConfig module is an externally defined UMD module.

### CDEConfiguration 
Interface for specifying properties to store configuration options.

**Current properties:**

| Property Name | Type |
| ------------- | ---- |
| ClinicalTrialsAPIServer | string |

### CDEDefaultConfiguration 
Class for specifying default values for runtime configuration options.

**Current properties:**

| Property Name | Type | Default Value |
| ------------- | ---- | ------------- |
| ClinicalTrialsAPIServer | string | clinicaltrialsapi-stage.cancer.gov |

### cdeConfig.js
Because cdeConfig.js contains server names (and may eventually contain other non-public values), it is not kept in source control. For now, the file is maintained by the OCPL team and will be provided upon request if it is necessary to update. 
#### cdeConfig.js example
_TBD_
#### Percussion instructions
_TBD_

## Notes
#### How to add a new option
_TBD_
