# REST Service Layer

It has an Ajax wrapper module which helps to have the REST service call with some sort of central approach. You can set variuos default options for all the Ajax calls like error/success handler, pre-ajax setups etc. at one place.

Internally it uses **jQuery** to make the ajax calls, so it's dependent on that. If you want, you can use another JS library or you can use your own too. But at the end of it, you must expose the `get` and the `post` methods of it. If needed, you can add additional methods too.

## Source
The source file we have for the service wrapper is the below location on the project:
<pre>/js/globals/http-service.js</pre>

## Usage
All you need to inject the service module with RequireJS like:

<code>var http = require("http");</code>

And then use the exposed API methods based on your needs:

<pre>http.get(options);
http.post(options);</pre>

## Configuration
You can set/change basic configuration of the service API you have here. In the referenced JS file of it, it sets the root path from `js/globals/app-config.js` which is been prepended in each **http** call you are trying to make.

Watch the line: `this.url = appConfig.urls.restRoot + this.url;` which comes under the `beforesend` setting of the ajax. 

If anything is there in terms of global ERROR handling, you can put it within the **defaultSettings.error** function before we execute the **errorCallback** of that respective http request.