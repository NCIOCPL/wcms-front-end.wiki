The core is located at _src/Scripts/NCI/UX/core and contains Typescript classes that should be used as the base for Pages, Enhancements and Components.

## Classes
### NCIBaseControl
This control is what underlies all Pages, Enhancements and Components.  

|Member|Visibility|Description|
|------|----------|-----------|
|init  |public    |This method is used to initialize the component. When items are initialized are not dictated by this, only that the control is initialized only once.|
|initialize|protected|This is an abstract method that must be implemented by an inheriting class. This is where any initialization should occur. (e.g. DOM manipulation, event wire-ups) It is called only once when a call is made to init(), and will not be called when init() is called again.|
|isDebug|protected|Helper method to determine if the request is in debug mode or not. (This is done by setting the query parameter debug=true)|
|getQueryParameterByName|protected|Helper method to get the value of a query parameter. If the url parameter is not supplied the current browser url will be used. NOTE: this will retrieve the first instance of a parameter. For example if the URL were ?param=dog&param=cat, and you called getQueryParameterByName(param) it would return dog.|

### NCIBasePage
The base class for all page classes. 

|Member|Visibility|Description|
|------|----------|-----------|
|onReady|protected|This is an abstract method that must be implemented by an inheriting class. This method is what is attached to the jQuery ready event.|
|initialize|protected|This is a concrete implementation of the NCIBaseControl's abstract initialize method. It attaches the onReady function to the jQuery ready event. This method should NOT be overridden in a page class unless you really know why you are doing it. In the future there could be other events that make sense to be wired up by a page (e.g. onLoad, onUnload).|

### NCIBaseEnhancement
This is the base class for all Enhancements.  It has no real implementation at this time and your concrete implementations of the enhancement will need to implement the initialize method.  In the future we may leverage Typescripts metadata extensions to allow you to decorate a NCIPage class with an array of enhancement classes to attach to various events.  So it is important to ensure that your enhancements extend the NCIBaseEnhancement class.
