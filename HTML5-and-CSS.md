## Say Hello to HTML Elements
HTML elements are written with a start tag, with an end tag, with the content in between:

`<tagname>content</tagname> `

The HTML element is everything from the start tag to the end tag:

Code: `<h1>Hello World</h1>`

Most HTML elements have an opening tag and a closing tag.

Opening tags look like this:

`<h1>`

Closing tags look like this:

`</h1>`

Note that the only difference between opening tags and closing tags is that closing tags have a slash after their opening angle bracket.


##  Headline with the h2 Element

The h2 element you enter will create an h2 element on the website.

This element tells the browser about the structure of your website. h1 elements are often used for main headings, while h2 elements are generally used for subheadings. 

There are also h3, h4, h5 and h6 elements to indicate different and new sections.

`<h1>Hello World</h1>`

`<h2>CatPhotoApp</h2>`


##  Inform with the Paragraph Element Complete

p elements are the preferred element for normal-sized paragraph text on websites. P is short for "paragraph".

You can create a p element like this:

`<p>I'm a p tag!</p>`

Create a p element below your h2 element, and give it the text "Hello Paragraph".

`<h1>Hello World</h1>`
`<h2>CatPhotoApp</h2>`
`<p>Hello Paragraph</p>`

## Uncomment HTML Complete

Commenting is a way that you can leave comments within your code without affecting the code itself.

Commenting is also a convenient way to make code inactive without having to delete it entirely.


## Comment out HTML Complete

Remember that in order to start a comment, you need to use <!-- and to end a comment, you need to use -->

Here you'll need to end the comment before your h2 element begins.

Comment out your h1 element and your p element, but leave your h2 element uncommented.

`<!--`
`<h1>Hello World</h1>`
`-->`
`<h2>CatPhotoApp</h2>`
`<!--`
`<p>Hello Paragraph</p>`
`-->`

## Fill in the Blank with Placeholder Text Complete

Web developers traditionally use lorem ipsum text as placeholder text. The 'lorem ipsum' text is randomly scraped from a famous passage by Cicero of Ancient Rome.

Lorem ipsum text has been used as placeholder text by typesetters since the 16th century, and this tradition continues on the web.

Well, 5 centuries is long enough. Since we're building a CatPhotoApp, let's use something called kitty ipsum text.

Replace the text inside your p element with the first few words of this kitty ipsum text: Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.

`<h1>Hello World</h1>`

`<h2>CatPhotoApp</h2>`

`<p>Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`

## Delete HTML Elements Complete

Let's remove the unnecessary elements so we can start building our CatPhotoApp.

Delete your h1 element so we can simplify our view.

`<h2>CatPhotoApp</h2>`

`<p>Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`

## Change the Color of Text Complete

Now let's change the color of some of our text.

We can do this by changing the style of your h2 element.

The style that is responsible for the color of an element's text is the "color" style.

Here's how you would set your h2 element's text color to blue:

`<h2 style="color: blue">CatPhotoApp</h2>`

Change your h2 element's style so that its text color is red.

`<h2 style="color:red">CatPhotoApp</h2>`

`<p>Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`

## Use CSS Selectors to Style Elements Complete

With CSS, there are hundreds of CSS properties that you can use to change the way an element looks on your page.

When you entered `<h2 style="color: red">CatPhotoApp</h2>`, you were giving that individual h2 element an inline style.

That's one way to add style to an element, but a better way is by using CSS, which stands for Cascading Style Sheets.

At the top of your code, create a style element like this:

`<style>`
`</style>`

Inside that style element, you can create a CSS selector for all h2 elements. For example, if you wanted all h2 elements to be red, your style element would look like this:

`<style>`
`  h2 {color: red;}`
`</style>`

Note that it's important to have both opening and closing curly braces ({ and }) around each element's style.  You also need to make sure your element's style is between the opening and closing style tags. Finally, be sure to add the semicolon to the end of each of your element's styles.

Delete your h2 element's style attribute and instead create a CSS style element. Add the necessary CSS to turn all h2 elements blue.

`<style>`
`  h2{color: blue;}`
`</style>`
`<h2>`
`  CatPhotoApp`
`</h2>`
`<p>  Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.`
`</p>`

## Use a CSS Class to Style an Element Complete

Classes are reusable styles that can be added to HTML elements.

Here's an example CSS class declaration:

    `<style>`
      `.blue-text {`
        `color: blue;`
      `}`
    `</style>`

You can see that we've created a CSS class called blue-text within the `<style>` tag.

You can apply a class to an HTML element like this:

`<h2 class="blue-text">CatPhotoApp</h2>`

Note that in your CSS style element, classes should start with a period. In your HTML elements' class declarations, classes shouldn't start with a period.

Inside your style element, change the h2 selector to `.red-text` and update the color's value from blue to red.

Give your h2 element the class attribute with a value of 'red-text'.

`<style>`
  `.red-text `
  `{`
    `color: red;`
  `}`
`</style>`

`<h2 class="red-text">`
  `CatPhotoApp`
`</h2>`

`<p>`
  Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.
`</p>`

## Style Multiple Elements with a CSS Class Complete

Remember that you can attach classes to HTML elements by using class="your-class-here" within the relevant element's opening tag.

Remember that CSS class selectors require a period at the beginning like this:

    `.blue-text {`
      `color: blue;`
    `}`

But also remember that class declarations don't use a period, like this:

`<h2 class="blue-text">CatPhotoApp</h2>`

Apply the red-text class to your h2 and p elements.

`<style>`
  `.red-text {`
    `color: red;`
 ` }`
`</style>`

`<h2 class="red-text">CatPhotoApp</h2>`

`<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>`

## Change the Font Size of an Element Complete

Font size is controlled by the font-size CSS property, like this:

    `h1 {`
      `font-size: 30px;`
    `}`

Create a second p element after the existing p element

Inside the same <style> tag that contains your red-text class, create an entry for p elements and set the font-size to 16 pixels (16px).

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



## Make Circular Images with a Border Radius Complete

## Link to External Pages with Anchor Elements Complete

## Nest an Anchor Element within a Paragraph Complete

## Make Dead Links using the Hash Symbol Complete

## Turn an Image into a Link Complete

## Create a Bulleted Unordered List Complete

## Create an Ordered List Complete

## Create a Text Field Complete

## Add Placeholder Text to a Text Field Complete

## Create a Form Element Complete

## Add a Submit Button to a Form Complete

## Use HTML5 to Require a Field Complete

## Create a Set of Radio Buttons Complete

## Create a Set of Checkboxes Complete

## Check Radio Buttons and Checkboxes by Default Complete

## Nest Many Elements within a Single Div Element Complete

## Give a Background Color to a Div Element Complete

## Set the ID of an Element Complete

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