# components
- partials are native to ejs
- use for nav bars, or footers or reusable piece of text that stays static.
example syntax
`<%- includes('partials/onepartial') %>`
this will look in a directory called partials and go into the file onepartial

now go into onepartial.ejs and make whatever html style elements you want to add and they will be added to wherever you put 'includes'

Partials are very useful for using the same HTML across multiple pages. 

For example if you wanted to use the same nav bar across your entire website, you need only create it once in a partial file then include it in all your ejs files right where you want it.

