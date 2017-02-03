## Change the Font Size of an Element 

Font size is controlled by the font-size CSS property, like this:

    `h1 {`
      `font-size: 30px;`
    `}`

Create a second p element after the existing p element. Inside the same <style> tag that contains your red-text class, create an entry for p elements and set the font-size to 16 pixels (16px).

`<style>`
  `.red-text {color: red;}`
   `p {font-size: 16px;}`
`</style>`

`<h2 class="red-text">`
  `CatPhotoApp`
`</h2>`

`<p class="red-text">`
  Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.
`</p>`

`<p>`
  Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.
`</p>`

## Set the Font Family of an Element

You can set an element's font by using the font-family property.

For example, if you wanted to set your h2 element's font to Sans-serif, you would use the following CSS:

    `h2 {`
      font-family: Sans-serif;
    `}`

Make all of your p elements use the Monospace font.

`<style>`
  `.red-text {`
    `color: red;`
 ` }`

 ` p {`
   ` font-size: 16px;`
   ` font-family: Monospace`
 ` }`
`</style>`

`<h2 class="red-text">`
 ` CatPhotoApp`
`</h2>`

`<p class="red-text">`
  `Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.`
`</p>`
`<p>`
  Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.
`</p>`

## Import a Google Font 

Now, let's import and apply a Google font

First, you'll need to make a call to Google to grab the Lobster font and load it into your HTML.

Copy the following code snippet and paste it into the top of your code editor:

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`

Now you can set Lobster as a font-family value on your h2 element.

Apply the font-family of Lobster to your h2 element.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`

`<style>`
 ` .red-text `
  `{`
    color: red;
`  }`

  p 
 ` {`
    font-size: 16px;
    font-family: Monospace;
 ` }`
`  h2 `
 ` {`
  `  font-family: Lobster;`
  `}`
`</style>`

`<h2 class="red-text">`
  CatPhotoApp
`</h2>`

`<p class="red-text">`
  Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.
`</p>`

`<p class="red-text">`
  Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.
`</p>`

## Specify How Fonts Should Degrade

There are several default fonts that are available in all browsers. These include Monospace, Serif and Sans-Serif.

When one font isn't available, you can tell the browser to "degrade" to another font.

For example, if you wanted an element to use the Helvetica font, but also degrade to the Sans-Serif font when Helvetica wasn't available, you could use this CSS style:

   ` p {`
     ` font-family: Helvetica, Sans-Serif;`
   ` }`

Now comment out your call to Google Fonts, so that the Lobster font isn't available. Notice how it degrades to the Monospace font.

`<!--<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">-->`
`<style>`
`  .red-text {`
   ` color: red;`
`  }`

`  h2 {`
    font-family: Lobster, Monospace;
  `}`

`  p {`
    font-size: 16px;
    font-family: Monospace;
 ` }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`
`<p class="red-text">Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>`

## Add Images to your Website

You can add images to your website by using the img element, and point to a specific image's URL using the src attribute.

An example of this would be:

`<img src="https://www.your-image-source.com/your-image.jpg">`

All img elements must have an alt attribute. The text inside an alt attribute is used for screen readers to improve accessibility and is displayed if the image fails to load.

Lets add an alt attribute to our img example above:

`<img src="https://www.your-image-source.com/your-image.jpg" alt="Author standing on a beach with two thumbs up. ">`

Note that in most cases, img elements are self-closing.

Try it with this image:

https://bit.ly/fcc-relaxing-cat

`<img src="https://bit.ly/fcc-relaxing-cat" `
          ` alt="My kitty">`
`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`

`<style>`
  `.red-text {`
   ` color: red;`
`  }`

 ` h2 {`
  `  font-family: Lobster, Monospace;`
 ` }`

 ` p {`
  `  font-size: 16px;`
  `  font-family: Monospace;`
 ` }`
`</style>`

`<h2 class="red-text">`
  CatPhotoApp
`</h2>`

`<p class="red-text">`
  Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.
`</p>`

`<p class="red-text">`
  Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.
`</p>`

## Size your Images 

CSS has a property called width that controls an element's width. Just like with fonts, we'll use px (pixels) to specify the image's width.

For example, if we wanted to create a CSS class called larger-image that gave HTML elements a width of 500 pixels, we'd use:

   ` <style>`
     ` .larger-image {`
      `  width: 500px;`
    `  }`
   ` </style>`

Create a class called smaller-image and use it to resize the image so that it's only 100 pixels wide.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`

`<style>`
 ` .red-text { color: red;}`
 ` .smaller-image { width: 100px;}`

 ` h2 {font-family: Lobster, Monospace;}`
 ` p {`
   ` font-size: 16px;`
    `font-family: Monospace;`
  `  }`
`</style>`


`<h2 class="red-text">CatPhotoApp</h2>`

`<img class="smaller-image" src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back. ">`

`<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`
`<p class="red-text">Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>`

## Add Borders Around your Elements 

CSS borders have properties like style, color and width

For example, if we wanted to create a red, 5 pixel border around an HTML element, we could use this class:

   ` <style>`
     ` .thin-red-border {`
       ` border-color: red;`
      `  border-width: 5px;`
      `  border-style: solid;`
     ` }`
   ` </style>`
Create a class called thick-green-border that puts a 10-pixel-wide green border with a style of solid around an HTML element, and apply that class to your cat photo.

Remember that you can apply multiple classes to an element by separating each class with a space within its class attribute. For example:

`<img class="class1 class2">`

Program:

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
  `.red-text {`
   ` color: red;`
  `}`
`  .thick-green-border `
 ` {`
  `  border-color: green;`
    `border-width: 10px;`
   ` border-style: solid;`
`  }`

  `h2 {`
  `  font-family: Lobster, Monospace;`
`  }`

 ` p {`
   ` font-size: 16px;`
   ` font-family: Monospace;`
 ` }`

  `.smaller-image {`
   ` width: 100px;`
`  }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<img class="smaller-image thick-green-border" src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back. ">`

`<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`
`<p class="red-text">Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>`

## Add Rounded Corners with a Border Radius 

Your cat photo currently has sharp corners. We can round out those corners with a CSS property called border-radius.

You can specify a border-radius with pixels. Give your cat photo a border-radius of 10px.

Note: this waypoint allows for multiple possible solutions. For example, you may add border-radius to either the .thick-green-border class or .smaller-image class.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
  `.red-text {`
   ` color: red;`
  `}`

 ` h2 {`
   ` font-family: Lobster, Monospace;`
  `}`

 ` p {`
   ` font-size: 16px;`
   ` font-family: Monospace;`
 ` }`

  `.thick-green-border {`
   ` border-color: green;`
   ` border-width: 10px;`
   ` border-style: solid;`
   ` border-radius: 10px;`
 ` }`

  `.smaller-image {`
  `  width: 100px;`
 ` }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<img class="smaller-image thick-green-border" src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back. ">`

`<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`
`<p class="red-text">Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>`

## Make Circular Images with a Border Radius

In addition to pixels, you can also specify a border-radius using a percentage.

Give your cat photo a border-radius of 50%.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
  `.red-text {`
  `  color: red;`
`  }`

 ` h2 {`
   ` font-family: Lobster, Monospace;`
`  }`

 ` p {`
   ` font-size: 16px;`
  `  font-family: Monospace;`
 ` }`

  `.thick-green-border {`
  `  border-color: green;`
 `   border-width: 10px;`
   ` border-style: solid;`
  `  border-radius: 50%;`
 ` }`

 ` .smaller-image {`
  `  width: 100px;`
 ` }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<img class="smaller-image thick-green-border" src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back. ">`

`<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`
`<p class="red-text">Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>`

## Link to External Pages with Anchor Elements 

a elements, also known as anchor elements, are used to link to content outside of the current page.

Here's an example:

`<p>Here's a <a href="http://freecodecamp.com"> link to Free Code Camp</a> for you to follow.</p>`

Create an a element that links to http://freecatphotoapp.com and has "cat photos" as its anchor text.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
  `.red-text {`
   ` color: red;`
 ` }`

`  h2 {`
  `  font-family: Lobster, Monospace;`
 ` }`

 ` p {`
   ` font-size: 16px;`
   ` font-family: Monospace;`
 ` }`

  `.thick-green-border {`
   ` border-color: green;`
   ` border-width: 10px;`
   ` border-style: solid;`
   ` border-radius: 50%;`
 ` }`

  `.smaller-image {`
    `width: 100px;`
 ` }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<img class="smaller-image thick-green-border" src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back. ">`

`<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`

`<p>Here's a <a href="http://freecatphotoapp.com"> cat photos</a> for you to follow.</p>`

`<p class="red-text">Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>`

## Nest an Anchor Element within a Paragraph

Here's an example:

`<p>Here's a <a href="https://freecodecamp.com"> link to Free Code Camp</a> for you to follow.</p>`

Nesting just means putting one element inside of another element.

Now nest your existing a element within a new p element (just after the existing h2 element) so that the surrounding paragraph says "View more cat photos", but where only "cat photos" is a link, and the rest of the text is plain text.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
  `.red-text {`
   ` color: red;`
 ` }`

  `h2 {`
    `font-family: Lobster, Monospace;`
  `}`

  `p {`
    `font-size: 16px;`
   ` font-family: Monospace;`
`  }`

 ` .thick-green-border {`
  `  border-color: green;`
  `  border-width: 10px;`
  `  border-style: solid;`
   ` border-radius: 50%;`
 ` }`

 ` .smaller-image {`
   ` width: 100px;`
 ` }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Here's a <a href="https://freecodecamp.com"> <a href="http://www.freecatphotoapp.com">cat photos</a>link to Free Code Camp</a> for you to follow. View more </p>`


`<img class="smaller-image thick-green-border" src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back. ">`

`<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`
`<p class="red-text">Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>`

## Make Dead Links using the Hash Symbol

Sometimes you want to add a elements to your website before you know where they will link.

This is also handy when you're changing the behavior of a link using jQuery, which we'll learn about later.

Replace the value of your a element's href attribute with a #, also known as a hash symbol, to turn it into a dead link.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
 ` .red-text {`
  `  color: red;`
 ` }`

 ` h2 {`
   ` font-family: Lobster, Monospace;`
 ` }`

 ` p {`
  `  font-size: 16px;`
   ` font-family: Monospace;`
 ` }`

 ` .thick-green-border {`
   ` border-color: green;`
  `  border-width: 10px;`
   ` border-style: solid;`
   ` border-radius: 50%;`
 ` }`

  `.smaller-image {`
  `  width: 100px;`
 ` }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<img class="smaller-image thick-green-border" src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back. ">`

`<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`
`<p class="red-text">Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>`

## Turn an Image into a Link 

You can make elements into links by nesting them within an a element.

Nest your image within an a element. Here's an example:

`<a href="#"><img src="https://bit.ly/fcc-running-cats" alt="Three kittens running towards the camera. "></a>`

Remember to use # as your a element's href property in order to turn it into a dead link.

Place the existing image element within an anchor element.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
`  .red-text {`
`    color: red;`
`  }`

`  h2 {`
`    font-family: Lobster, Monospace;`
`  }`

`  p {`
`    font-size: 16px;`
`    font-family: Monospace;`
`  }`

`  .thick-green-border {`
`    border-color: green;`
`    border-width: 10px;`
`    border-style: solid;`
`    border-radius: 50%;`
`  }`

`  .smaller-image {`
`    width: 100px;`
`  }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#"><img class="smaller-image thick-green-border" src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back. "></a>.</p>`


`<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`
`<p class="red-text">Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>`

## Create a Bulleted Unordered List 

HTML has a special element for creating unordered lists, or bullet point-style lists.

Unordered lists start with a `<ul>` element. Then they contain some number of `<li>` elements.

For example: 

  `  <ul>`
   `   <li>milk</li>`
    `  <li>cheese</li>`
  `  </ul>`

would create a bullet point-style list of "milk" and "cheese".

Remove the last two p elements and create an unordered list of three things that cats love at the bottom of the page.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
`  .red-text {`
`    color: red;`
`  }`

`  h2 {`
`    font-family: Lobster, Monospace;`
`  }`

`  p {`
 `   font-size: 16px;`
`    font-family: Monospace;`
 ` }`

 ` .thick-green-border {`
  `  border-color: green;`
  `  border-width: 10px;`
 `   border-style: solid;`
 `   border-radius: 50%;`
 ` }`

`  .smaller-image {`
`    width: 100px;`
`  }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<a href="#"><img class="smaller-image thick-green-border" src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back. "></a>`

`<ul>`
 ` <li>milk</li>`
  `<li>fish</li>`
 ` <li>sleep</li>`
`</ul>`

## Create an Ordered List 

HTML has a special element for creating ordered lists, or numbered-style lists.

Ordered lists start with a `<ol>` element. Then they contain some number of `<li>` elements.

For example:

   ` <ol>`
    `  <li>Garfield</li>`
    `  <li>Sylvester</li>`
   ` </ol>`

would create a numbered list of "Garfield" and "Sylvester".

Create an ordered list of the top 3 things cats hate the most.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
 ` .red-text {`
`    color: red;`
`  }`

`h2 {`
   ` font-family: Lobster, Monospace;`
  `}`

 ` p {`
 `   font-size: 16px;`
 `   font-family: Monospace;`
`  }`

 ` .thick-green-border {`
  `  border-color: green;`
  `  border-width: 10px;`
 `   border-style: solid;`
  `  border-radius: 50%;`
 ` }`

 ` .smaller-image {`
   ` width: 100px;`
`  }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<a href="#"><img class="smaller-image thick-green-border" alt="A cute orange cat lying on its back. " src="https://bit.ly/fcc-relaxing-cat"></a>`

`<p>Top 3 things cats hate:</p>`
`<ol>`
 ` <li>cat nip</li>`
 ` <li>laser pointers</li>`
  `<li>lasagna</li>`
`</ol>`

`<p>Things cats love:</p>`
`<ul>`
`  <li>cat nip</li>`
`  <li>laser pointers</li>`
 ` <li>lasagna</li>`
`</ul>`
`<p>Top 3 things cats hate:</p>`

## Create a Text Field

Now let's create a web form.

Text inputs are a convenient way to get input from your user.

You can create one like this:

`<input type="text">`

Note that input elements are self-closing.

Create an input element of type text below your lists.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
 ` .red-text {`
  `  color: red;`
`  }`

 ` h2 {`
  `  font-family: Lobster, Monospace;`
 ` }`

 ` p {`
 `   font-size: 16px;`
 `   font-family: Monospace;`
 ` }`

 ` .thick-green-border {`
 `   border-color: green;`
 `   border-width: 10px;`
 `   border-style: solid;`
 `   border-radius: 50%;`
`  }`

`  .smaller-image {`
`    width: 100px;`
`  }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<a href="#"><img class="smaller-image thick-green-border" alt="A cute orange cat lying on its back. " src="https://bit.ly/fcc-relaxing-cat"></a>`

`<p>Things cats love:</p>`
`<ul>`
 ` <li>cat nip</li>`
 ` <li>laser pointers</li>`
 ` <li>lasagna</li>`
`</ul>`
`<p>Top 3 things cats hate:</p>`
`<ol>`
 ` <li>flea treatment</li>`
 ` <li>thunder</li>`
  `<li>other cats</li>`
`</ol>`

`<input type="text">`


## Add Placeholder Text to a Text Field

Your placeholder text is what appears in your text input before your user has input anything.

You can create placeholder text like so:

`<input type="text" placeholder="this is placeholder text">`

Set the placeholder value of your text input to "cat photo URL".

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
 ` .red-text {`
  `  color: red;`
 ` }`

`  h2 {`
 `   font-family: Lobster, Monospace;`
`  }`

`  p {`
  `  font-size: 16px;`
  `  font-family: Monospace;`
`  }`

  `.thick-green-border {`
 `   border-color: green;`
  `  border-width: 10px;`
 `   border-style: solid;`
`    border-radius: 50%;`
`  }`

`  .smaller-image {`
 `   width: 100px;`
`  }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<a href="#"><img class="smaller-image thick-green-border" alt="A cute orange cat lying on its back. " src="https://bit.ly/fcc-relaxing-cat"></a>`

`<p>Things cats love:</p>`
`<ul>`
 ` <li>cat nip</li>`
 ` <li>laser pointers</li>`
`  <li>lasagna</li>`
`</ul>`
`<p>Top 3 things cats hate:</p>`
`<ol>`
 ` <li>flea treatment</li>`
 ` <li>thunder</li>`
 ` <li>other cats</li>`
`</ol>`
`<input type="text" placeholder="cat photo URL">`

## Create a Form Element

You can build web forms that actually submit data to a server using nothing more than pure HTML. You can do this by specifying an action on your form element.

For example:

`<form action="/url-where-you-want-to-submit-form-data"></form>`

Nest your text field in a form element. Add the action="/submit-cat-photo" attribute to this form element.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
`  .red-text {`
 `   color: red;`
`  }`

`  h2 {`
`    font-family: Lobster, Monospace;`
`  }`

 ` p {`
  `  font-size: 16px;`
 `   font-family: Monospace;`
`  }`

`  .thick-green-border {`
`    border-color: green;`
 `   border-width: 10px;`
`    border-style: solid;`
  `  border-radius: 50%;`
`  }`

`  .smaller-image {`
 `   width: 100px;`
`  }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<a href="#"><img class="smaller-image thick-green-border" alt="A cute orange cat lying on its back. " `src="https://bit.ly/fcc-relaxing-cat"></a>

`<p>Things cats love:</p>`
`<ul>`
 ` <li>cat nip</li>`
 ` <li>laser pointers</li>`
 ` <li>lasagna</li>`
`</ul>`
`<p>Top 3 things cats hate:</p>`
`<ol>`
`  <li>flea treatment</li>`
`  <li>thunder</li>`
 ` <li>other cats</li>`
`</ol>`

`<form action="/submit-cat-photo"><input type="text" placeholder="cat photo URL"></form>`

## Add a Submit Button to a Form 

Let's add a submit button to your form. Clicking this button will send the data from your form to the URL you specified with your form's action attribute.

Here's an example submit button:

`<button type="submit">this button submits the form</button>`

Add a submit button to your form element with type submit and "Submit" as its text.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
 ` .red-text {`
  `  color: red;`
 ` }`

 ` h2 {`
  `  font-family: Lobster, Monospace;`
 ` }`

 ` p {`
  `  font-size: 16px;`
  `  font-family: Monospace;`
`  }`

 ` .thick-green-border {`
  `  border-color: green;`
  `  border-width: 10px;`
   ` border-style: solid;`
  `  border-radius: 50%;`
`  }`

 ` .smaller-image {`
  `  width: 100px;`
 ` }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<a href="#"><img class="smaller-image thick-green-border" alt="A cute orange cat lying on its back. " src="https://bit.ly/fcc-relaxing-cat"></a>`

`<p>Things cats love:</p>`
`<ul>`
 ` <li>cat nip</li>`
`  <li>laser pointers</li>`
 ` <li>lasagna</li>`
`</ul>`
`<p>Top 3 things cats hate:</p>`
`<ol>`
`  <li>flea treatment</li>`
`  <li>thunder</li>`
`  <li>other cats</li>`
`</ol>`
`<form action="/submit-cat-photo">`
 ` <input type="text" placeholder="cat photo URL"><button type="submit">Submit</button>`
`</form>`

## Use HTML5 to Require a Field 

You can require specific form fields so that your user will not be able to submit your form until he or she has filled them out.

For example, if you wanted to make a text input field required, you can just add the word required within your input element, you would use: `<input type="text" required>`

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
 ` .red-text {`
   ` color: red;`
 ` }`

 ` h2 {`
 `   font-family: Lobster, Monospace;`
 ` }`

`  p {`
 `   font-size: 16px;`
 `   font-family: Monospace;`
`  }`

 ` .thick-green-border {`
 `   border-color: green;`
 `   border-width: 10px;`
 `   border-style: solid;`
 `   border-radius: 50%;`
`  }`

 ` .smaller-image {`
`    width: 100px;`
`  }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<a href="#"><img class="smaller-image thick-green-border" alt="A cute orange cat lying on its back. " src="https://bit.ly/fcc-relaxing-cat"></a>`

`<p>Things cats love:</p>`
`<ul>`
 ` <li>cat nip</li>`
`  <li>laser pointers</li>`
 ` <li>lasagna</li>`
`</ul>`
`<p>Top 3 things cats hate:</p>`
`<ol>`
`  <li>flea treatment</li>`
`  <li>thunder</li>`
`  <li>other cats</li>`
`</ol>`
`<form action="/submit-cat-photo">`
 ` <input type="text" placeholder="cat photo URL" required>`
 ` <button type="submit">Submit</button>`
`</form>`

## Create a Set of Radio Buttons

You can use radio buttons for questions where you want the user to only give you one answer.

Radio buttons are a type of input

Each of your radio buttons should be nested within its own label element.

All related radio buttons should have the same name attribute.

Here's an example of a radio button:

`<label><input type="radio" name="indoor-outdoor"> Indoor</label>`

Add a pair of radio buttons to your form. One should have the option of indoor and the other should have the option of outdoor.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
 ` .red-text {`
 `   color: brown;`
 ` }`

`  h2 {`
  `  font-family: Lobster, Monospace;`
 ` }`

`  p {`
 `   font-size: 16px;`
 `   font-family: Monospace;`
`  }`

 ` .thick-green-border {`
 `   border-color: green;`
  `  border-width: 10px;`
   ` border-style: solid;`
  `  border-radius: 50%;`
`  }`

 ` .smaller-image {`
 `  width: 100px;`
 ` }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<a href="#"><img class="smaller-image thick-green-border" alt="A cute orange cat lying on its back. " src="https://bit.ly/fcc-relaxing-cat"></a>`

`<p>Things cats love:</p>`
`<ul>`
 ` <li>cat nip</li>`
  `<li>laser pointers</li>`
`  <li>lasagna</li>`
`</ul>`
`<p>Top 3 things cats hate:</p>`
`<ol>`
 ` <li>flea treatment</li>`
`  <li>thunder</li>`
 ` <li>other cats</li>`
`</ol>`

`<label><input type="radio" name="indoor-outdoor"> Indoor</label>`
`<label><input type="radio" name="indoor-outdoor"> Outdoor</label>`

`<form action="/submit-cat-photo">`
 ` <input type="text" placeholder="cat photo URL" required>`
 ` <button type="submit">Submit</button>`
`</form>`

## Create a Set of Checkboxes 

Forms commonly use checkboxes for questions that may have more than one answer.

Checkboxes are a type of input

Each of your checkboxes should be nested within its own label element.

All related checkbox inputs should have the same name attribute.

Here's an example of a checkbox:

`<label><input type="checkbox" name="personality"> Loving</label>`

Add to your form a set of three checkboxes. Each checkbox should be nested within its own label element. All three should share the name attribute of personality.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
 ` .red-text {`
 `   color: red;`
`  }`

`  h2 {`
   ` font-family: Lobster, Monospace;`
`  }`

 ` p {`
  `  font-size: 16px;`
  `  font-family: Monospace;`
 ` }`

 ` .thick-green-border {`
  `  border-color: green;`
  `  border-width: 10px;`
  `  border-style: solid;`
`    border-radius: 50%;`
`  }`

`  .smaller-image {`
`    width: 100px;`
 ` }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<a href="#"><img class="smaller-image thick-green-border" alt="A cute orange cat lying on its back. " src="https://bit.ly/fcc-relaxing-cat"></a>`

`<p>Things cats love:</p>`
`<ul>`
 ` <li>cat nip</li>`
 ` <li>laser pointers</li>`
` <li>lasagna</li>`
`</ul>`
`<p>Top 3 things cats hate:</p>`
`<ol>`
 ` <li>flea treatment</li>`
`  <li>thunder</li>`
 ` <li>other cats</li>`
`</ol>`
`<form action="/submit-cat-photo">`
`  <label><input type="radio" name="indoor-outdoor"> Indoor</label>`
`  <label><input type="radio" name="indoor-outdoor"> Outdoor</label>`
  
 ` <label><input type="checkbox" name="personality"> Loving</label>`
 ` <label><input type="checkbox" name="personality"> Loving</label>`
 ` <label><input type="checkbox" name="personality"> Loving</label>`
  
`  <input type="text" placeholder="cat photo URL" required>`
 ` <button type="submit">Submit</button>`
`</form>`

## Check Radio Buttons and Checkboxes by Default

You can set a checkbox or radio button to be checked by default using the checked attribute.

To do this, just add the word "checked" to the inside of an input element. For example:

`<input type="radio" name="test-name" checked>`

Set the first of your radio buttons and the first of your checkboxes to both be checked by default.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
`  .red-text {`
`    color: red;`
`  }`

`  h2 {`
 `   font-family: Lobster, Monospace;`
`  }`

`  p {`
 `   font-size: 16px;`
 `   font-family: Monospace;`
`  }`

 ` .thick-green-border {`
 `   border-color: green;`
 `   border-width: 10px;`
 `   border-style: solid;`
`    border-radius: 50%;`
 ` }`

`  .smaller-image {`
  `  width: 100px;`
`  }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<a href="#"><img class="smaller-image thick-green-border" alt="A cute orange cat lying on its back. " src="https://bit.ly/fcc-relaxing-cat"></a>`

`<p>Things cats love:</p>`
`<ul>`
`  <li>cat nip</li>`
 ` <li>laser pointers</li>`
`  <li>lasagna</li>`
`</ul>`
`<p>Top 3 things cats hate:</p>`
`<ol>`
`  <li>flea treatment</li>`
 ` <li>thunder</li>`
`  <li>other cats</li>`
`</ol>`
`<form action="/submit-cat-photo">`
 ` <label><input type="radio" name="indoor-outdoor" checked> Indoor</label>`
`  <label><input type="radio" name="indoor-outdoor"> Outdoor</label>`
 ` <label><input type="checkbox" name="personality" checked> Loving</label>`
`  <label><input type="checkbox" name="personality"> Lazy</label>`
`  <label><input type="checkbox" name="personality"> Energetic</label>`
`  <input type="text" placeholder="cat photo URL" required>`
`  <button type="submit">Submit</button>`
`</form>`

## Nest Many Elements within a Single Div Element 

The div element, also known as a division element, is a general purpose container for other elements.

The div element is probably the most commonly used HTML element of all. It's useful for passing the CSS of its own class declarations down to all the elements that it contains.

Just like any other non-self-closing element, you can open a div element with `<div>` and close it on another line with `</div>`.

Try putting your opening div tag above your "Things cats love" p element and your closing div tag after your closing ol tag so that both of your lists are within one div.

Nest your "Things cats love" and "Things cats hate" lists all within a single div element.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
`  .red-text {`
 `   color: red;`
`  }`

`  h2 {`
  `  font-family: Lobster, Monospace;`
`  }`

`  p {`
 `   font-size: 16px;`
`    font-family: Monospace;`
` }`

`  .thick-green-border {`
 `   border-color: green;`
  `  border-width: 10px;`
 `   border-style: solid;`
 `   border-radius: 50%;`
 ` }`

`  .smaller-image {`
`    width: 100px;`
  `}`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<a href="#"><img class="smaller-image thick-green-border" alt="A cute orange cat lying on its back. " src="https://bit.ly/fcc-relaxing-cat"></a>`

`<div>`

`<p>Things cats love:</p>`
`<ul>`
`  <li>cat nip</li>`
`  <li>laser pointers</li>`
`  <li>lasagna</li>`
`</ul>`
`<p>Top 3 things cats hate:</p>`
`<ol>`
 ` <li>flea treatment</li>`
`  <li>thunder</li>`
 ` <li>other cats</li>`
`</ol>`

`<form action="/submit-cat-photo">`
 ` <label><input type="radio" name="indoor-outdoor" checked> Indoor</label>`
 ` <label><input type="radio" name="indoor-outdoor"> Outdoor</label>`
 ` <label><input type="checkbox" name="personality" checked> Loving</label>`
 ` <label><input type="checkbox" name="personality"> Lazy</label>`
`  <label><input type="checkbox" name="personality"> Energetic</label>`
`  <input type="text" placeholder="cat photo URL" required>`
`  <button type="submit">Submit</button>`
`</form>`

`</div>`

## Give a Background Color to a Div Element 

You can set an element's background color with the background-color property.

For example, if you wanted an element's background color to be green, you'd put this within your style element:

    `.green-background {`
     ` background-color: green;`
   ` }`

Create a class called silver-background with the background-color of silver. Assign this class to your div element.

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`
`<style>`
 ` .red-text {`
   ` color: red;`
 ` }`

 ` h2 {`
 `   font-family: Lobster, Monospace;`
`  }`

 ` p {`
  `  font-size: 16px;`
`    font-family: Monospace;`
 ` }`

 ` .thick-green-border {`
  `  border-color: green;`
   ` border-width: 10px;`
   ` border-style: solid;`
   ` border-radius: 50%;`
`  }`

`  .smaller-image {`
  `  width: 100px;`
`  }`
 ` .silver-background {`
 `   background-color: silver;`
 ` }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p>Click here for <a href="#">cat photos</a>.</p>`

`<a href="#"><img class="smaller-image thick-green-border" alt="A cute orange cat lying on its back. " src="https://bit.ly/fcc-relaxing-cat"></a>`

`<div class="silver-background">`
 ` <p>Things cats love:</p>`
 ` <ul>`
  `  <li>cat nip</li>`
   ` <li>laser pointers</li>`
   ` <li>lasagna</li>`
 ` </ul>`
`  <p>Top 3 things cats hate:</p>`
 ` <ol>`
  `  <li>flea treatment</li>`
 `   <li>thunder</li>`
  `  <li>other cats</li>`
 ` </ol>`
`</div>`

`<form action="/submit-cat-photo">`
`  <label><input type="radio" name="indoor-outdoor" checked> Indoor</label>`
`  <label><input type="radio" name="indoor-outdoor"> Outdoor</label>`
 ` <label><input type="checkbox" name="personality" checked> Loving</label>`
 ` <label><input type="checkbox" name="personality"> Lazy</label>`
 ` <label><input type="checkbox" name="personality"> Energetic</label>`
 ` <input type="text" placeholder="cat photo URL" required>`
  <button type="submit">Submit</button>`
`</form>`

## Set the ID of an Element



## Use an ID Attribute to Style an Element Complete

## Adjusting the Padding of an Element Complete

## Adjust the Margin of an Element Complete

## Add a Negative Margin to an Element Complete

## Add Different Padding to Each Side of an Element Complete

## Add Different Margins to Each Side of an Element Complete

## Use Clockwise Notation to Specify the Padding of an Element Incomplete

## Use Clockwise Notation to Specify the Margin of an Element Incomplete

## Style the HTML Body Element Incomplete

## Inherit Styles from the Body Element Incomplete

## Prioritize One Style Over Another Incomplete

## Override Styles in Subsequent CSS Incomplete

## Override Class Declarations by Styling ID Attributes Incomplete

## Override Class Declarations with Inline Styles Incomplete

## Override All Other Styles by using Important Incomplete

## Use Hex Code for Specific Colors Incomplete

## Use Hex Code to Mix Colors Incomplete

## Use Abbreviated Hex Code Incomplete

## Use RGB values to Color Elements Incomplete

## Use RGB to Mix Colors

