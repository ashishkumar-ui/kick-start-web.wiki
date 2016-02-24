There is central place where you can keep your application related global configurations like REST URLs etc. The file location for this is:
<pre>js/globals/app-config.js</pre>

This returns an object where you can keep all central configurations. Below is the code structure:
<pre>
define(function (require) {
    "use strict";
    return {
        app: {
            name: "UI Framework : Test Application",
            author: "Ashish Kumar",
            version: "1.0.0"
        },
        urls: {
            restRoot: "/data/"
        }
    };
});
</pre>