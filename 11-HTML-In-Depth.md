# Semantic & Meta Tags:

## HTML & CSS IRL:

With semantic HTML we describe the content of a web page. This allows search engines and screen-readers to understand what content is on your page.

A couple of semantic elements we have used thus far are:
 - Heading tags: `<h1>`
 - Paragraph Tags: `<p>`
 - List tags: `<ul>` `<ol>`

For a typical HTML page we can devide our body up into the header, main and footer sections:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <header>
    </header>
    <main>
    </main>
    <footer>        
    </footer>
</body>
</html>
```

Within the `<header>` tag we typically add our navbars with `<nav>` and our logos.

In the `<main>` part we usually have two more semantic tags called `<section>` and `<article>`.

In the `<footer>` we add any additional content that we need on our web page.

Here is a [Cheat Sheet](https://learntheweb.courses/topics/html-semantics-cheat-sheet/) to semantic HTML.

## Metadata:

When a search engine analyses your web page it looks at the html files, media and content. If it finds links, it will follow them until it has gone through all the links. After the analyzing, it will rank the website according to a bunch of criteria. 

Meta tags define metadata about a web page. We add the meta tag the the head of our document.
```html
<head>
  <meta name="author" content="Your Name">
</head>
```

The **name** attribute specifies the name of the metadata and the **content** the metadata contained within it. 

[Cheat Sheet](https://www.coursera.org/learn/html-and-css-in-depth/supplement/8QDS1/metadata-cheat-sheet)

## Bare Bone Layout:

Below is a general folder/file layout template for a webpage:

 - index.html
 - css
  > style.css
 - js
  > js.js

## Layout Design:
As you build web pages throughout your career, you’ll notice that many pages follow similar layouts and structures. This is the outcome of many years of research into user interface design and user experience. Different companies, libraries and frameworks then adopt the resulting best practices.

### Top navbar layout:
Websites often have a top navbar layout to provide a set of essential anchor links to the user. These typically link to the main areas of the website, such as product pages, careers pages or contact pages.

![Screenshot 2022-12-17 193748](https://user-images.githubusercontent.com/67701001/208254321-61fd58f4-d516-4d09-856b-450bbb50963d.png)

### Carousel layout:
Product-focused websites often use a large carousel on their homepage to highlight their featured products, discounts and offers. The carousel contains content items that will rotate through the carousel area at a fixed interval.

![Screenshot 2022-12-17 193828](https://user-images.githubusercontent.com/67701001/208254346-0618a0ae-9a38-4d60-933a-b273a5fd791a.png)

### Dashboard layout:
Dashboard layouts are often used in enterprise software for managing various web applications. They typically feature a sidebar for navigation with the main content area containing forms for configuration or reporting data such as graphs and tables. This trendy layout provides a good user experience for business users.

![Screenshot 2022-12-17 193903](https://user-images.githubusercontent.com/67701001/208254374-73bf8a60-6d2a-4746-afac-0b9f6815b7b8.png)

You can explore more of these layouts on the bootstrap [examples](https://getbootstrap.com/docs/5.2/examples/) page.

## UX With Meta Tags:

When we share links with other people across social networks, we often see a preview of the link as below:

![Screenshot 2022-12-18 102747](https://user-images.githubusercontent.com/67701001/208288576-cc7f5eea-621b-4db6-a784-5e26687e6f48.png)

We can use meta tags to accomplish this.

The Open Graph Protocol was established to allow web pages to describe themselves to social networks. The meta tags used in Open Graph are also added to the head element in your HTML file, however they are slightly different.
```html
<head>
  <meta property="og:title" content="My first web page">
</head>
```

The `property` is used to define the name and the `content` is used to define the value. Each `property` starts with the `og:` tag.
We have different properties for our meta tags:
 - `og:title` : Title of the page
 - `og:type` : Type of content
 - `og:url` : Web address for page
 - `og:image` : Image to de displayed

![Screenshot 2022-12-18 103415](https://user-images.githubusercontent.com/67701001/208288795-099bb341-abbc-45c5-9856-4427fb3417bc.png)

There are many more properties that we can use.

Here are some Resources for it:
 - [Add open graph social metadata- Twitter](https://www.digitalocean.com/community/tutorials/how-to-add-twitter-card-and-open-graph-social-metadata-to-your-webpage-with-html)
 - [Open graph protocol](https://ogp.me/)
 - [Using open graph protocol on website](https://www.freecodecamp.org/news/what-is-open-graph-and-how-can-i-use-it-for-my-website/)
 - [Meta OGP guide for webmasters](https://developers.facebook.com/docs/sharing/webmasters/)


# User Input & Forms:

## Forms & Validation:

We use forms to capture user input. A pit fall that we as developers need to be aware of is the _garbage in, garbage out_ principle. We need to make sure that the data inputted into the form is valid data. We have two forms of validation, client side validation & server side validation.

Client side validation checks for errors when the data is entered into the form. It provides immediate feedback. We either do this with the browser or with JavaScript.

Server side validation checks for errors after the form has been submitted to the server. In general it is more secure as user cannot temper with the form in many ways before it is processed. We can run more complex checks with server side validation.

HTML has a couple of input types to perform client side validation:
 - `number`
 - `password`
 - `email`
 - `date`

And many [more](https://www.w3schools.com/html/html_form_input_types.asp).

Here is a simple example of a from:
```html
<form action="">
    <div>
        <label for="user_first_name">First Name:</label><br>
        <input type="text" name="user_first_name" id="user_first_name">
    </div>
    <div>
        <label for="user_last_name">Last Name:</label><br>
        <input type="text" name="user_last_name" id="user_last_name">
    </div>
    <div>
        <label for="user_email">Email:</label><br>
        <input type="email" name="user_email" id="user_email">
    </div>
    <div>
        <label for="user_password">Password:</label><br>
        <input type="password" name="user_password" id="user_password">
    </div>
    <div>
        <label for="user_confirm_password">Confirm Password:</label><br>
        <input type="password" name="user_confirm_password" id="user_confirm_password">
    </div>
    <div>
        <button type="submit">Sign Up</button>
    </div>
</form> 
```

To make a field required we can add the `required` attribute to the fields that need to be:
```html
<input type="email" name="user_email" id="user_email" required>
```

We can also provide a minimum and a maximum length for the text fields:
```html
<input type="password" name="user_password" id="user_password" required minlength="3" maxlength="5">
```

We can use CSS to turn an invalid input type to red when the data entered is invalid:
```css
input:focus:invalid{
  border: 2px solid red;
}
```

## Radio Buttons:

Radio buttons are a convenient way to surface a bunch of options to a user which they can only select one option of the commination presented:
```html
<fieldset>
  <input type="radio" value="2" name="size"> 2 people
  <input type="radio" value="4" name="size"> 4 people
  <input type="radio" value="6" name="size"> 6 people
</fieldset>
<fieldset>
  <input type="radio" value="indoors" name="location"> Indoors
  <input type="radio" value="outdoors" name="location"> Outdoors
</fieldset>
```

Here is a [Cheat Sheet](https://www.codecademy.com/learn/fecp-22-building-interactive-websites/modules/wdcp-22-html-forms/cheatsheet) to form elements.

## More Form Elements:

THere are hundereds of form elemts we can use, below are a couple of examples.

### Range Selection:
```html
<lable for="booking_people">Number of People</lable>
<input type="range" id="booking_people" name="booking_people" min="1" max="8" value="4" oninput="this.nextElementSibling.value=this.value">
<output>4</output>
```

### Datalists
```html
<input id="booking_location" name="booking_location" list="locations">
<datalist id="locations">
  <option value="Downtown">Downtown</option>
  <option value="Uptown">Uptown</option>
</datalist>
```

# Media Elements:

## Video & Audio:

HTML `<video>` and `<audio>` tags are used to display video and audio files in the web browser.
```html
<video width="320" height="240" controls>
  <source src="https://www.youtube.com/watch?v=dQw4w9WgXcQ" type="video/mp4">
</video>

<audio loop controls>
  <source src="https://open.spotify.com/track/4cOdK2wGLETKBW3PvgPWqT?si=d7ba551889bd463d" type="audio/ogg">
</audio>
```

## Canvas:

The canvas element can be used to do 2d animations within it and it will be rendered in your browser.
```
