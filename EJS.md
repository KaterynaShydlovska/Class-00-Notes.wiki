**What is EJS?**

What is the "E" for? "Embedded?" Could be. How about "Effective," "Elegant," or just "Easy"? EJS is a simple templating language that lets you generate HTML markup with plain JavaScript. No religiousness about how to organize things. No reinvention of iteration and control-flow. It's just plain JavaScript.

Install
It's easy to install EJS with NPM.

$ npm install ejs
Use
Pass EJS a template string and some data. BOOM, you've got some HTML.

let ejs = require('ejs'),
    people = ['geddy', 'neil', 'alex'],
    html = ejs.render('<%= people.join(", "); %>', {people: people});
Browser support
Download a browser build from the latest release, and use it in a script tag.

<script src="ejs.js"></script>
<script>
  let people = ['geddy', 'neil', 'alex'],
      html = ejs.render('<%= people.join(", "); %>', {people: people});
</script>


**Options**

_cache_  Compiled functions are cached, requires filename

_filename_  Used by cache to key caches, and for includes

_context_ Function execution context

_compile_ Debug When false no debug instrumentation is compiled

_client_ Returns standalone compiled function

_delimiter_ Character to use with angle brackets for open/close

_debug_ Output generated function body

_with Whether or not to use with() {} constructs. If false then the locals will be stored in the locals object.

_locals_ Name Name to use for the object storing local variables when not using with Defaults to locals

_rmWhitespace_ Remove all safe-to-remove whitespace, including leading and trailing whitespace. It also enables a safer version of -%> line slurping for all scriptlet tags (it does not strip new lines of tags in the middle of a line).

_escape_ The escaping function used with <%= construct. It is used in rendering and is .toString()ed in the generation of client functions. (By default escapes XML).

_outputFunctionName_  Set to a string (e.g., 'echo' or 'print') for a function to print output inside scriptlet tags.

_async _When true, EJS will use an async function for rendering. (Depends on async/await support in the JS runtime.

**Tags**

<% 'Scriptlet' tag, for control-flow, no output
<%_ ‘Whitespace Slurping’ Scriptlet tag, strips all whitespace before it
<%= Outputs the value into the template (HTML escaped)
<%- Outputs the unescaped value into the template
<%# Comment tag, no execution, no output
<%% Outputs a literal '<%'
%> Plain ending tag
-%> Trim-mode ('newline slurp') tag, trims following newline
_%> ‘Whitespace Slurping’ ending tag, removes all whitespace after it


**Conclusion**

EJS let's us spin up quick applications when we don't need anything too complex. By using partials and having the ability to easily pass variables to our views, we can build some great applications quickly.