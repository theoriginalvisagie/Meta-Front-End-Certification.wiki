# Intro To HTML:

## What is HTML?
A key task in building something is set up the frame. The frame guides the rest of the building process. An HTML page creates the frame for your website/webapp.

The first webpage was created in 1989.

HTML stands for Hyper Text Markup Language.

HTML is a text file that consists of elements and tags. These files have a ```.html``` suffix, such as ```index.html```.
When you visit a website the first page often returned from the servers is an ```index.html``` page.

![Screenshot 2022-11-26 145225](https://user-images.githubusercontent.com/67701001/204089906-3ed06d2c-fba4-47b5-a3cc-2e0d701822c5.png)

Each HTML element consists of a tag with opening and closing angle brackets.
ex:
```html
<p>This is a paragraph tag</p>
```
**NB** Not all tags have a pared closing tag as above.
ex:
```html
<input type='text'>
```
The above example is a self-closing HTML tag.

The HTML specification(rules/structure) is maintained by the _World Wide Web Consortium(W3C)_. Whenever these these specifications change a new version is specified, the current version is **HTML5**.

## HTML Documents:

One does not need to host HTML files on server to view them. You can simply save them on your machine and open them with your browser to view them.

To start creating an HTML page. Open up your IDE, in this case we are using Visual Studio Code. Create a new file called ```index.html```.

![Screenshot 2022-11-26 150343](https://user-images.githubusercontent.com/67701001/204090353-2fe003bf-5f39-4483-8fb8-dd446b0f8390.png)

Before we start building our page, we need a bit of code that we call Boiler Plate Code:
```html
<!DOCTYPE html>
    <html>
        <head>
            <title></title>
        </head>
        <body>
           
        </body>
</html>
```

The _DOCTYPE_ tell the browser that this is a HTML page. 
Between your opening and closing ```<html></html>``` is where you content is going to live.

You will see there is a pear of ```<head>``` tags. Within these tags is where you define your website's title, ```<title>My First Web Page</title>``` and any relevant style sheets and JavaScript files.

Between the opening and closing ```<body>``` tags is where your content is going to live.

We will add a Heading with two subheadings and a paragraph underneath each heading. The full code will look like as follows:
```html
<!DOCTYPE html>
    <html>
        <head>
            <title>Little Lemon</title>
        </head>
        <body>
            <h1>Our Menu:</h1>
            <h2>Falafel</h2>
            <p>Chickpea, Herbs and Spices.</p>
            <h2>Pasta Salad</h2>
            <p>Lettuce, Vegetables and Mozzarella.</p>
        </body>
</html>
```

Save your file and open it up in your browser and it should look like this:

![Screenshot 2022-11-26 145225](https://user-images.githubusercontent.com/67701001/204090591-95f6f0cc-3390-46d8-9522-c4e183d211f7.png)

To read up more about HTML tags you can head over to the [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML) documentation.

## Linking Documents:

To link HTML files, we use an anchor tag, ```<a></a>```.

As per the previous section, create a new file called ```location.html``` and add your boiler code with a heading and a paragraph tag.
```html
<!DOCTYPE html>
    <html>
        <head>        
            <title>Little Lemon</title>
        </head>
        <body>
            <h1>Our Location:</h1>
            <p>123 Home Road, Main District, Capital City.</p>
        </body>
    </html>
```

After you have done this navigate back to ```index.html``` and add the following anchor tag below your last paragraph.
```html
<a href="location.html">Our Location</a>
```

The text withing the _href_ part is your path to the next file and the _Our Location_ text is the text you want to display to the user for them to click on.

Save the file and run it in your browser.

**index.html**
```html
<!DOCTYPE html>
    <html>
        <head>
            <title>Little Lemon</title>
        </head>
        <body>
            <h1>Our Menu:</h1>
            <h2>Falafel</h2>
            <p>Chickpea, Herbs and Spices.</p>
            <h2>Pasta Salad</h2>
            <p>Lettuce, Vegetables and Mozzarella.</p>

            <a href="location.html">Our Location</a>
        </body>
</html>
```

**location.html**
```
<!DOCTYPE html>
    <html lang="en">
        <head>        
            <title>Little Lemon</title>
        </head>
        <body>
            <h1>Our Location:</h1>
            <p>123 Home Road, Main District, Capital City.</p>
        </body>
    </html>
```

## Adding Images:

Images add more life to your pages. Images do not get inserted in the HTML file, but rather they get linked to it in the same way as an _anchor_ tag.

Add two images to your project folder and then we are going to link them using the _img_ tag. We use the image tag as follows:
```html
  <img src="falafel.png" alt="falafel picture"><h2>Falafel</h2>
```

The _src_ specifies the path to your image, and the _alt_ is a description of the image. We add a description just incase our browser can't load the image, this way the user can still see what the image is supposed to be about.

You will notice that the images are huge when you load your page again and we can resize them by adding a _width_ and a _height_ attribute to the _img_ tag:

```html
<img src="falafel.png" alt="falafel picture" width='250px' height='150px'><h2>Falafel</h2>
```

**index.html**
```html
<!DOCTYPE html>
    <html>
        <head>
            <title>Little Lemon</title>
        </head>
        <body>
            <h1>Our Menu:</h1>
            <h2>Falafel</h2>
            <img src="falafel.png" alt="" srcset="" width='250px' height='150px'>
            <p>Chickpea, Herbs and Spices.</p>
            <h2>Pasta Salad</h2>
            <img src="pasta_salad.jpg" alt="" srcset="" width='250px' height='150px'>
            <p>Lettuce, Vegetables and Mozzarella.</p>

            <a href="location.html">Our Location</a>
        </body>
</html>
```

**Web Page:**

![Screenshot 2022-11-26 153715](https://user-images.githubusercontent.com/67701001/204091675-f7fe0c79-bb4f-4f2e-ab14-cb60bab2eed4.png)

## HTML Tables:

Table are a convenient way to organize data. We create table in the following way:

We start by add the _table_ opening and closing tags:
```html
<table>
</table>
```

In between these tags we add our row tags, **please note** for every row you want in your table, you need to add an opening and closing _tr_ tag:
```html
<table>
  <tr>
  </tr>
  <tr>
  </tr>
  <tr>
  </tr>
</table>
```

Above we are adding three rows, now we need to add the data for each row. In the first row we are going to use _heading_ tags ```<th></th>``` to add our headings and then in the next two rows we are going to use _data_ tags ```<td></td>``` to display our data:
```html
<table>
  <tr>
    <th>Heading 1:</th>
    <th>Heading 2:</th>
  </tr> 
  <tr>
    <td>Data Row 1 A</td>
    <td>Data Row 1 B</td>
  </tr>
  <tr>
    <td>Data Row 2 A</td>
    <td>Data Row 2 b</td>
  </tr>
</table>
```

Add a table to your ```idex.html``` page and give it a heading of price and dish.

**index.html**
```html
<!DOCTYPE html>
    <html>
        <head>
            <title>Little Lemon</title>
        </head>
        <body>
            <h1>Our Menu:</h1>
            <h2>Falafel</h2>
            <img src="falafel.png" alt="" srcset="" width='250px' height='150px'>
            <p>Chickpea, Herbs and Spices.</p>
            <h2>Pasta Salad</h2>
            <img src="pasta_salad.jpg" alt="" srcset="" width='250px' height='150px'>
            <p>Lettuce, Vegetables and Mozzarella.</p>

            <a href="location.html">Our Location</a>

            <style>
                table,th,td{
                    border: 1px solid black;
                }
            </style>

            <table>
                <tr>
                    <th>Dish</th>
                    <th>Price</th>
                </tr>
                <tr>
                    <td>Falafel</td>
                    <td>$10.00</td>
                </tr>
                <tr>
                    <td>Pasta Salad</td>
                    <td>$12.00</td>
                </tr>
            </table>
        </body>
</html>
```

Save the file and run it in your browser:

![Screenshot 2022-11-26 155150](https://user-images.githubusercontent.com/67701001/204092244-49cdd04c-b9be-4b3b-a911-3c050be78590.png)

## HTML Forms:

HTML forms are a useful way to get information for the user. When you enter data into a form the form submits a request to the server, where the data will be processed.

![HTTP Request froms](https://user-images.githubusercontent.com/67701001/204130880-99d08a7f-66a1-440f-a7f6-1bc5c5460bb0.png)


We define forms by using the ```<form>``` tags:
```html
<form action='submit.php' method='post'>
</form>
```

A from has a action and a method attribute:
| Attribute | Usage |
| --------- | ----- |
| action | The page where the form needs to be submitted to. |
| method | The method needed for the submission, _GET_ or _POST_ |

All the elements that you need you define inbetween the ```<form>``` tags.

A simple Log in form will be built as such:
```html
<form action='login.php' method='post'>
  <label for='username'>Username:</label>
  <input type='text' name='username' />
  <label for='password'>Password:</label>
  <input type='password' name='password' />
</form>
```

HTML has a dedicated password type field that will hide the characters typed.

To read more about forms and input types, you can go [here](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form).

## The DOM:

Users need to be able to interact with the elements on the page. An HTML document must be presented in a certain way so that JavaScript code can update it. We use the Document Object Model(DOM).

![DOM](https://user-images.githubusercontent.com/67701001/204131180-2dc14ab1-3799-4c8e-a5e2-0d43eef03ebf.png)

The DOM is simply a tree structure of the objects on your page.

The DOM has a series of objects, each representing a single HTML element.

![Objexts](https://user-images.githubusercontent.com/67701001/204131240-2839cc58-07ea-471c-a5c6-0a30d9f72ac7.png)

![Tree](https://user-images.githubusercontent.com/67701001/204131273-8e30be46-5429-4047-8a31-2282e910b2ed.png)

The above is just an example if a simple web page. We as developers can use and access the DOM to make our websites dynamic. 

To read more about the DOM, go [here](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction).

## Web Accessibility:

We need to be able to build websites in such a way that everyone can access and use them. 

Web Accessibility is to allow people with disabilities to understand, navigate and interact with websites. It includes all disability such as:
 - Audio & Visual
 - Cognitive & Neurological
 - Physical and Speech

Click [here](https://developer.mozilla.org/en-US/docs/Learn/Accessibility/HTML) to read more about WA.

Web Accessibility needs to be taken into account from the start of a project, it becomes extremely difficult to rewrite code down the line to have it conform to the WAI (Web Accessibility Initiative).

# CSS Basics:

CSS or Cascading Styling Sheet, is a way that we style websites. You can think of how you style a house, with art, paint, curtains etc. It brings life to your website.

## Selecting and Styling:

There are 5 elements in CSS we need to understand.

The declaration block starts with a left curly bracket (_{_) and ends with a right curly bracket (_}_). Between these are the style declarations.
The first element is the selector, this indicates which element(s) you wish to style. The declaration block holds information about the properties you are going to apply to the element.

```css
h1{
  color: blue;
  background-color: grey;
}
```

Each declaration block has a property and value pair. In the above example the properties we are changing are the ```color``` and ```background-color``` properties, we give them values of ```blue``` and ```grey``` respectively. This tell the browser how to display our ```h1``` elements.

A useful extension to have installed on Visual Studio Code is the Live Preview from Microsoft. This enables you to view changes to your web page in real time.

We define CSS rules in ```.css``` files. Generally we will create a css file called ```style.css``` and then we will need to link it in our HTML file as follows:

You will create a ```link``` tag in the ```<head>``` part of your HTML file and give it a _rel_ of _stylesheet_ with with an _href_ with the path to your style sheet.
```html
<link rel="stylesheet" href="style.css">
```

To read more about CSS go [here](https://developer.mozilla.org/en-US/docs/Web/CSS).

CSS has specificity, which is an important part of working with it. To read more click [here](https://www.w3schools.com/css/css_specificity.asp).

## Box Model:

The box model helps us to create a structured layout on our websites to allow users eyes to easily flow through the content.

The web browser need to know how to display the HTML elements on the screen. To this, it allocates a rectangle box to each element. 

![Box Model](https://user-images.githubusercontent.com/67701001/204135040-116bcd4d-8016-4a75-820f-580bd0600e7d.png)

CSS rules are applied to the boxes.

Every Box consists of Four Parts:
 - Content: Actual content of the element.
 - Border: Different types of border styles and width.
 - Padding: Extends the content width.
 - Margin: Extends on the padding and border.

Click [here](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Box_Model/Introduction_to_the_CSS_box_model) to read more.

