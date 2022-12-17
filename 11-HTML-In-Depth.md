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