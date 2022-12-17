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

## MEtadata: