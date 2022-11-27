# Intro To UI Frameworks and Libraries:

Just as you can either cook a meal on your own, or by using a recipe, so can we as developers either build a website from scratch or by using frameworks and libraries.

## Working With Libraries:

We know that we write code in our application and then in turn it communicates with API's provided by libraries and frameworks. 

![Screenshot 2022-11-27 181721](https://user-images.githubusercontent.com/67701001/204145776-7ba2688b-db07-4a01-becb-da1846fd750e.png)

We will need to include the libraries and frameworks with the application if we are going to deploy it to a live server.

These are called _dependencies_, because our application depends on it.

A library we can use is called **Bootstrap**. You can navigate to the [docs](https://getbootstrap.com/docs/5.2/getting-started/introduction/) to read up on it.

We need to include the library in our ```<head>``` tags just as we would a normal CSS file.
```html
<head>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-rbsA2VBKQhggwzxH7pPCaAqO46MgnOM80zW1RWuH61DGLwZJEdK2Kadq2F9CUG65" crossorigin="anonymous">
</head>
```

We need to add the JavaScript Library as well. We add a ```script``` link to the ```<body>``` part of our HTML file.
```html
<body>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-kenU1KFdBIe4zVF0s0G1M5b4hcpxyD9F7jL+jjXkk+Q2h455rYXK/7HAuoJl+0I4" crossorigin="anonymous"></script>
</body>
```

A full boiler plate example will look as follows:
```html
<!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="UTF-8">
            <meta http-equiv="X-UA-Compatible" content="IE=edge">
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-rbsA2VBKQhggwzxH7pPCaAqO46MgnOM80zW1RWuH61DGLwZJEdK2Kadq2F9CUG65" crossorigin="anonymous">
            <title>Document</title>
        </head>
        <body>
            <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-kenU1KFdBIe4zVF0s0G1M5b4hcpxyD9F7jL+jjXkk+Q2h455rYXK/7HAuoJl+0I4" crossorigin="anonymous"></script>
        </body>
    </html>
```