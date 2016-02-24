We have a central of keeping all the REST related urls at one place only and we do it in one of our global js located at
<pre>js/globals/service-config.js</pre>

If you have a large application, try managing the URLs by module so that things are not messed up with each other.
Base code with example:
<pre>
define(function (require) {
    "use strict";

    return {
        global: {

        },
        testModule: {
            getPrograms: "program-list.json"
        }
    };
});
</pre>