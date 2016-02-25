With the help of a very popular and commonly used template engine known as  [handlebars](http://handlebarsjs.com/), we have built the templating manager which parses all the templates in the page and stores in a some sort of repository and then you can use the same whenever you need any of those. You also can define partials and use them within the templates too.

## Injecting Template Manager
You need to inject the template manager first in the module where you need it. The framework in built on top of requirejs, so this is quite quick:
<pre>var template = require("templateManager");</pre>

It returns an object with 2 things in it:
- **api**: reference of handlebarjs
- **repository**: object collection of all the templates
- **load**: Loads external template and makes it available in repository

> Note: all the partials are also registered during the template manager initialization.

## Creating Template
You define the template in handlebarjs way. Here is how you can create a new template in your HTML:
<pre>
&lt;script name="programList" type="text/x-handlebars-template">
        &lt;table border="1" cellpadding="4">
            &lt;thead>
                &lt;tr>
                    &lt;th>SN.&lt;/th>
                    &lt;th>Program Name&lt;/th>
                &lt;/tr>
            &lt;/thead>
            &lt;tbody>
                {{#each this}}
                &lt;tr>
                    &lt;td>{{@index}}&lt;/td>
                    &lt;td data-program-id="{{id}}">{{name}}&lt;/td>
                &lt;/tr>
                {{else}}
                &lt;tr>
                    &lt;td colspan="2">No program found!&lt;/td>
                &lt;/tr>
                {{/each}}
            &lt;/tbody>
        &lt;/table>
    &lt;/script>
</pre>

> Note: Don't forget to keep 2 mandatory things in your template definition within the script tag:
> - **name**: this template will the stored with this name in template manager repository.
> - **type**: This is manadotory to have like mentioned above because this is only way temaplate manager will recognise it as template.

## Using Templates
Templates defined in the page are available in **repository** key with the template manager with respective names. Here is an example:
<pre>$("#container").append(template.repository.programList(resp));</pre>

## Creating Partials
You can create the partials exactly in the same way you create the templates, just a minor change is the value of the type  attribute in script tag.
<pre>
&lt;!-- Registering Partial -->
&lt;script name="nav" type="text/x-handlebars-partial">
	&lt;ul>
		&lt;!-- Using i18n within template -->
		&lt;li>&lt;a href="/">Home&lt;/a>&lt;/li>
		&lt;li>&lt;a href="/contact.html">Contact&lt;/a>&lt;/li>
	&lt;/ul>
	&lt;p>Some partial content here&lt;/p>
&lt;/script>
</pre>

If you noticed, the value of the type attribute for partial is `text/x-handlebars-partial` unlike the template which has the value of it `text/x-handlebars-template`.

## Using Partials in templates
It's exactly the same way, you use partials in handlebarjs. Here is an example:
<pre>
&lt;script name="test" type="text/x-handlebars-template">
	&lt;!-- Using registered partial with template -->
	{{> nav}}
	&lt;div class="entry">
		&lt;h1>{{title}}&lt;/h1>
		&lt;div class="body">
			{{body}}
			&lt;p>&lt;b>Using Partial with handlebar template:&lt;/b>&lt;/p>
		&lt;/div>
	&lt;/div>
&lt;/script>
</pre>

## Loading External templates
You can load template from any external files too. All you need to do is to use the **load** method exposed from the API. Here is an example below:
<pre>
// Syntax
template.load(templateUrl, templateName);

// Example
template.load("partial.html", "externalTemplateExample");
</pre>