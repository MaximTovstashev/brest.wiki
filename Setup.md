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