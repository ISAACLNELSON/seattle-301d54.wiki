# Embedded Javascript Templating (ejs)
ejs is another templating tool kind of like handlebars.js (but easier to use in my opinion) You can use it to easily append elements to the html from javascript, but whats even more cool is the ability to inject javascript into the HTML via ejs. You can even use ejs to utilize conditional statements or loops within your html, as long as its all enclosed in the appropriate ejs tags.
An example...
`<% for(let key in obj){ %>`

`<% if(obj.key === 'example'){ %>`

`<p>we can insert a variable like this <%= obj.key %></p>`

  `<% } %>`

`<% } %>`

## Setup format
1. make sure you did NPM init
2. `npm intsall ejs`
3. `let ejs = require('ejs');`
