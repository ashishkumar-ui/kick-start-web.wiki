Each application needs some common utility library which keeps methods you use across the application like date format conversion method, method to show user messages etc. We call them utility function or helpers. The are quire common, but we can not keep them everywhere in all the modules, so we usually create a utility module. In this framework we have this too. The path of this is:
<pre>js/globals/utils.js</pre>

## Base Code
<pre>
define(function (require) {
    "use strict";

    return {
        test: function (msg) {
            var testMsg = msg || ">> Utils: I am a test utility function";

            console.log(testMsg);
            return testMsg;
        }
    };
});
</pre>

This return an Object with all the methods you keep in it. So you can define all the helper functions here which you would be using everywhere.

## Using Utilities
First of all you need to inject this in the module where you want to use some of the methods defined in utility library. Here is how you can inject it:
<pre>var utils = require("utils");</pre>

Then the variable **utils** has the reference of all the methods defined there. Which can use like:
<pre>var testVal = utils.test("Msg Text");</pre>