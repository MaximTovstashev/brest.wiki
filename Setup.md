# Application file

In your application file:

```javascript
	// Require brest library
	const Brest = require('brest');
	const brest = new Brest(require('%path_to_settings%'));
```

If you want to use pre-initialized `express.js` and `app()`, you provide them as additional parameters to Brest:

```javascript
	// Require brest library
	const Brest = require('brest');
	const express = require('express');
	
	const app = express();
	const brest = new Brest(require('%path_to_settings%'), express, app);
```

# Brest working directories

By default, Brest uses `./api/` path for the `Resource` files. Different path for the `Resource` files can be provided in settings `apiPath` parameter, or
by calling 

```javascript
brest.bindPath([API_PATH, ADDITIONAL_API_PATH, /*...*/]);
```

For each path provided, `Brest` will go through all `.js` files in the folder, attempting to aquire `Resource` descriptions.