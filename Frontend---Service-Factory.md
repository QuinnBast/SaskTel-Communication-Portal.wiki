# Service Factory

The [ServiceFactory.jsx](https://github.com/QuinnBast/SaskTel-Communication-Portal/blob/master/frontend/js/comps/ServiceFactory.jsx) file is a factory that generates a service based on information pulled from the user's services that are retrieved from an API endpoint. Based on the service name, the service factory is able to assign the services and their XmlEditable components to fully generate a setting that is configurable within the page.

### Creating a new service in the factory

In order to configure a new service in the factory, an additional case needs to be added to the switch statement. This can be easily done, and within the case statement, the appropriate configuration of the Service and XmlEditables needs to be generated.

A service can be created with the following syntax:

```js
<Service hasEdit
    hasToggle
    activePath={["RootElement", "active"]}
    name={"Service Name"}
    uri={"/someUri"}
    onEdit={onEdit}
    tooltip={"Tooltip Text"}
```
In this syntax, the props are defined below:

| Prop name | Description | Type | Example |
| --- | --- | --- | --- |
| hasEdit | If the service has an 'Edit' button in the menu. | Boolean | `true/false` |
| hasToggle | If the service has a toggle button to activate itself. | Boolean | `true/false` |
| activePath | If a toggle is specified, the [XmlLocation](https://github.com/QuinnBast/SaskTel-Communication-Portal/wiki/Frontend---XmlParse) which indicates where the 'active' value is located in the Xml response. | Array of strings | `["RootElement", "active"]` |
| name | The name of the setting to display. | String | `"Setting Name"` <br/> `"Do Not Disturb"` |
| uri | The API endpoint to use to load information about the service. A GET request is always sent. | String | `"/endpoint"` |
| onEdit | THe function that gets called when the 'Edit' button is pressed. This function is passed into the ServiceFactory component from the CarouselManager in order to allow the CarouselManager to handle rotating to the configuration page. | Function | `onEdit //This function is passed into the ServiceFactory` |
| tooltip | The text to display when hovering over a tooltip icon. | String | "This service allows you to do things." |

### Configuring the Edit page

Once the service has been created, if any additional settings for the service need to be configured (ie, if the service has more than just an 'active' tag), then additional XmlEditable components need to be defined in order for the 'Edit' page to be generated with the ability to change other options in the Xml. Note: This means the service must have the 'hasEdit' flag.

For example, an Xml dataset with the following tags would need an additional XmlEditable component:

```xml
<RootElement>
</RootElement>
```