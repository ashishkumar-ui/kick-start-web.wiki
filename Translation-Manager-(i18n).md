We have a very good integrated feature of **Localization** also known as **Internationalization** _(i18n)_. There is a separate module of this kept under global js location:
<pre>js/globals/translation-manager.js</pre>

## Inject Translation Manager
If you need Internationalization in your application, you can inject the Translation Manager in the respective module like:
<pre>translationManager = require("translationManager")</pre>

> **Note:** It's suggested that you keep the translation manager at the first module you load in the application, so that functionality is initialized before it's been used.

## Using Translation Manager with Static HTML
You can use translation manager with static html. In whatever HTML tag, you want to localize the text, you just need to add one `data-i18n` attribute and the put the referencing label key in that like:
<pre>&lt;p data-i18n="global-ajax-error-401">401 message&lt;/p></pre>

##### Localization for title attr, placeholder text etc.:
If there is something that you want to localize other than text of it, you can do it with putting the attribute name followed by a "." after the localilazation key. Example:
<pre>&lt;input data-i18n="label-1.placeholder" /></pre>

You can put multiple attribute too:
<pre>&lt;input data-i18n="label-1.placeholder.title" /></pre>

##### Localization for input value, HTML content etc.:
If there is something other than the text but not as attribute for example value of an input field or the HTML content of some tag, you can do that too:
<pre>
&lt;input data-i18n="label-1.placeholder.val" />
&lt;p data-i18n="global-ajax-error-401.title.html">401 message&lt;/p>
</pre>

> So, the idea works behind it is, if whatever you put after the **.** is found as method for DOM Element in jQuery, that will be executed, otherwise it will set attribute with that name.

## Using Translation Manager with Templates
We have integrated the translation manager with template manager. We are using handlebarjs as template engine, and there we have registered a helper with the name `i18n`. You can use it like:
<pre>
&lt;script name="test" type="text/x-handlebars-template">
	&lt;div class="entry">
		&lt;h1>{{title}}&lt;/h1>
		&lt;div class="body">
			{{body}}
			&lt;p>&lt;b>Using Localization with handlebar template:&lt;/b> {{i18n "global-menu-home"}}&lt;/p>
		&lt;/div>
	&lt;/div>
&lt;/script>
</pre>

## Using Translation Manager within JavaScript
A reference of i18n function returned in translation manager module which can be used like:
<pre>var labelText = translationManager.i18n("label-key");</pre>