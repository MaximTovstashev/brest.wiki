

The API URL made with `Brest` can be separated into the following parts:
 
**`[METHOD]`** `[Host] <Prefix> <Version> [Resource] {Endpoint}`
 
- **`[METHOD]`** is HTTP Endpoint, like **`GET`** or **`POST`**. You're expected to use **`GET`** for retrieving resources, **`POST`** for creating new resources,
**`PUT`** for updating existing resources and **`DELETE`** for deleting them, but that's not a strict rule. 
You can limit to **`GET`** and **`POST`** or to any other set of HTTP verbs of your choice
- `[Host]`. It is your server host. Like `example.com` or `127.0.0.1:8080`
- `<Prefix>`. Arbitrary string to precede the rest of your URI. It is empty by default an can be assigned through `api_url.prefix` setting
- `<Version>`. API version. By default it is `/v1/`. It is set through `version` field in `Resource` file description and can be switched off via `api_url.unversioned` setting.
- `[Resource]`. The resource your API exposes access to. Like `user` or `package`. For the `Resource` part of the URI the `Resource` file name is used. Since 0.4.6 it can be overridden via "noun" Resource description parameter.

API resource are expected to export object files with the following structure:

```javascript
module.exports = {
    version: 1,
    description: 'Resource description', //Description for the possible documentation engines    
    endpoints: [
        //List of the endpoint objects
    ]
}
```

Here, the version property and the filename define the beginning of the endpoints' URI. For instance, if API object from ./api/persons.js has property version: 1, the URI will start with /v1/user. 

Overriding resource name: 

```javascript
module.exports = {
    version: 1,
    noun: 'new_name',
    description: 'Resource description', //Description for the possible documentation engines    
    endpoints: [
        //List of the endpoint objects
    ]
}
```

After that, the resource objects description is used:

Endpoint object has the following structure (properties placed alphabetically):

```javascript
const endpoint =  
{
	allowCORS: false, //default: false. Allow CORS for this endpoint

	description: 'Some description goes here', //Description for the documentation engines
	
	disabled: {environment: 'dev'}, //Disable condition. See 2.5 Enable/disable conditions
	
	enabled: ['foobar'], //Enable condition. See 2.5 Enable/disable conditions
	
	/**
	 * Handler function: receives Express JS object and a callback function.
	 * If no handler provided, blank handler will return error
	 */
	handler: function(req, callback) {
		callback(err, result, options);
	},
	
	method: 'POST', //default: GET. HTTP method required.
	
	middle: [], //Custom middleware for the endpoint
	
	noAuth: false, //default: false. If true, no authentication is needed for this resource
    
	/**
	 * Obsolete endpoint flag
	 * If true, warning message is written to console each time the endpoint is called
	 * Optionally can be a string with proposed new uri
	 */
	obsolete: true|"new/uri",
	
	reject: ['field1', 'field2'],	  //Unconditionally remove fields from response
	
	screen: {noAuth: ['some_field']}, //Remove fields from response. Currently for noAuth only
	
	stub: false, //default: false. If true, resource returns "Not implemented yet" message.

	upload: {}, //Multer settings object (see 3.3 for details)

	uri: ":fooId", //additional params, if any
