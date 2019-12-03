# Jquery
Jquery is a Javascript file that you include into your html. It enables you to access elements using CSS like selectors and then do something to them via Jquery methods. You can access an element using Jquery by using this syntax `$()` once you have somthing selected,(in this case well use an h1) you can use one of many Jquery methods on it to achieve any number of results. 
$('h1').hide();
this code would access all h1's on the page and hide them.
There are lots of ways to select different elements, most of which mirror CSS, a few examples are...
- $('#anElementsID')
- $('.anElementsClass')
- $('ul li:odd') every odd li in an unordered list
- $('ul li:nth-child(3n)') every 3rd element in an unordered list

