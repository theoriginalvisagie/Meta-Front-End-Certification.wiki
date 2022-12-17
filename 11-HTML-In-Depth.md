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




