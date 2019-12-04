# HandleBar.js
Handlebar.js is a templating engine, it is based on a templating language called Mustache but Mustache is not a dependency to use Handlebar.js in your code. 
## Step 1: add it
From File
`<script src="handlebars-v2.0.0.js"></script>`

From CDN
`<script src="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/2.0.0/handlebars.js"></script>`

## Step 2: create your template
- add a script tag into your HTML
- give it an appropriate id name
- This is important, set the scripts type to
 `type="text/x-handlebars-template"`
- within your new handlebar script you can start writing the content you want to work with as normal HTML, example...
 `<p>You can find me in {{city}}. My address is {{number}} {{street}}.</p>`
- the {{}} syntax in the above example is from the handlebar.js, this is you saying that you want to put variables in these spots later. Kind of like when you write a function and replace the actual variable names with parameters that the function takes in.
- and of course you need a target HTML tag, for example..
 `<div id="target-tag"></div>`

That's about as far as i got on Handlbars.js for now, I'll come back and reiterate over the article as needed.

# Flexbox Layout
Flex layout gives you the tools to organize content much easier than messing with margin or positioning while inside a parent element!

1st, set the containing element to `display: flex;`
now all the elements inside can be affected by the flex rules
here are some flex rules you can set.
- flex wrap - what way will the content wrap around? normal like a document from left to right again and again, no wrap, or wrap reverse
- justify content - this is like the align text property but for child elements, very useful and lots of options for alignment.
- align-items - this one is a little more like vertical alignment or if you want your content to stretch from top to bottom of the parent element.