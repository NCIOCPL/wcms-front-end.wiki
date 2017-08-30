The CDE configuration service is used to retrieve environment-specific JavaScript configuration values for the content delivery engine (CDE). This allows configuration settings to be specified at runtime rather than being baked into the JavaScript at build-time. 

The code is located at /_src/Scripts/NCI/Services/cde-configuration-service. 

### CDEConfigurationService 
Interface for retrieving environment-specific JavaScript configuration values.

|method|description|
|------|-----------|
|getConfiguration|Gets the runtime configuration options for the current runtime environment (eg. A service URL specific to the lower tiers).|

### CDERuntimeConfig

## model
### CDEConfiguration 
### CDEDefaultConfiguration 

## cdeConfig.js