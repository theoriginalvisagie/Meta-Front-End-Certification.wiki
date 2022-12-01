# How The Web Works:
## How The Internet Works:

Two or more devices are connect to one another either by means of wired or wireless connection. This is called a network. An issue that arises is that every device needs to be connected to every other device. We eliminate this by using a switch, it connects multiple device to one another and switches can connect to switches, this is called an _inter connected network_ or the **internet**.

## Servers:
Servers provide the content that we see and consume on our devices every day. It provides a serves to a user/client. These servers are stored inside data centers with hundreds of other servers. Servers are purposely built. A server that has to store images will be built different to a server that needs to store plain text.

The focus point is a webserver, they have many different functionalities as seen below:
![Screenshot 2022-11-24 195438](https://user-images.githubusercontent.com/67701001/203844181-51a4f2fd-06e5-4ec1-b189-b3263f06dbb5.png)

Another function of a web server is to handle a web request. When you open a browser and type in the address to a website this get's sent to the server via a web request and returns the website you are trying to access.

## What are websites?
Websites are a way to store information _online_ that can be accessed from any where around the world. A web page is just a text document. Developers use more sophisticated tool to work with web pages. The three main technologies are:
 - HTML: Structures the content
 - CSS: Colors and Style
 - JavaScript: Dictates user interactions

When a copy of the webpage is sent to your computer, the code is executed in sequential order, from first to last. The browser creates the building blocks(_page rendering_). 

## What is a web browser?
A browser is software that you use to access the internet. It sends a request to a server which then returns a response that your browser then displays on your screen.
![Screenshot 2022-11-24 200502](https://user-images.githubusercontent.com/67701001/203845709-50c3f065-14c8-401c-af27-d47fdbf5807a.png)


The browser and server communicate using HTTP(Hyper Text Transfer Protocol)
![Screenshot 2022-11-24 200616](https://user-images.githubusercontent.com/67701001/203845722-3b502a1a-b5a0-4050-a891-899a67e0cef7.png)

## Web Hosting:
One does not need specialized hardware to get a website on the internet.

Web hosting is a service where you place your content and files on a server. Hosting companies provide 24/7 uptime.

There are a couple of different types of hosting:
 - Shared Hosting: Cheapest, share a server with other websites.
 - Virtual Private Hosting: Dedicated hardware fixed per VPS instance.
 - Dedicated Hosting: One server dedicated to you.
 - Cloud Hosting: Run in a cloud environment spread across multiple servers.
![Screenshot 2022-11-24 201037](https://user-images.githubusercontent.com/67701001/203846052-e4780e4b-bc3e-4935-a5a1-02ee6106fa2a.png)

# Core Internet Technologies:

## Internet Protocols:
Data sent across the internet can not be accomplished without IP addresses. IP addresses can be seen as a physical address for each device.
There are two types of protocols, IPv4 and IPv6.

In IPv4 an IP address contains 4 octets separated by dots: ```192.0.2.235```

In IPv6 it is made up of 8 groups of hexadecimal digits separated by a colon: ```4257:0a00:1567:0200:ff00:0042:8329```

When you send data across a network you send the data in intervals called **IP Packets**.
These packets contain headers and payload.

## HTTP:
HTTP is an operation protocol. It is communication protocol used whenever you browse the web. It is used to transfer HTML, CSS and JavaScript documents across the internet. It is a request-response based protocol. Your browser makes a request to a server and in turn the server responds back to you.
![Screenshot 2022-11-24 203556](https://user-images.githubusercontent.com/67701001/203848753-82900fab-4b3b-42b8-af69-52b5978b73eb.png)

HTTP requests are made up of:
 - Method
 - Path
 - Version
 - Headers

Most common HTTP requests are:
| HTTP Method | Description |
| ----------- | ----------- |
| GET | The client requests a resource on the web server. |
| POST | The client submits data to a resource on the web server. |
| PUT | The client replaces a resource on the web server. |
| DELETE | The client deletes a resource on the web server. |

![Screenshot 2022-11-24 203759](https://user-images.githubusercontent.com/67701001/203848974-9b4d6250-88dc-4026-86d7-eb47653a79c5.png)

There are 5 groups of status codes, they are grouped by the first number of the code: 
 - Informational: 100 - 199
 - Successful: 200 - 299
 - Redirection: 300 - 399
 - Client Error: 400 - 499
 - Server Error: 500 - 599

HTTPS is the secure version of HTTP. It uses encryption to communicate to and from the server and browser. Before the content is sent it gets encrypted. 

## HTML, CSS & JavaScript
Most websites are made up of HTML, CSS and JavaScript. Generally speaking they are 3 separate files:
 - index.html: Structure of the page.
 - style.css: style of the page/elements.
 - script.js: functionality of the website.

![Screenshot 2022-11-24 205020](https://user-images.githubusercontent.com/67701001/203850160-b1fabb76-c9f6-429a-8658-99fd8df8b73c.png)

With all three files linked together, your web app is fully functional.

## Webpages, Websites & Web Apps:

A webpage is usually a single page made up of HTML, CSS and JavaScript. It Displays content in your browser.

A Website is a collection of webpages being displayed on the internet. If all the pages exist under the same domain name then they are considered as a website.

A Web App get's confused with a website, the key difference is the level of interactivity. A web app is way more interactive than a website.

## Developer Tools:

We can inspect what is going wring in our code by using the developer tools within your browser. 

To open the tools you can press the ```f12``` key on your keyboard. There are multiple tabs that pop up in your developer tools.

![Screenshot 2022-11-24 211123](https://user-images.githubusercontent.com/67701001/203852262-2622937b-a8a7-4654-99a0-5c1c7796ce58.png)

 - Console: Outputs JS logs and error
 - Sources: All content for the current page.
 - Network: Inspect the timeline and details of http requests and responses for the web page
 - Performance: Shows what the web browser is doing over time
 - Memory: Displays the parts of your code that are consuming the most resources
 - Elements: Use this tab to inspect the documents, HTML elements and their properties

One can edit the contents of a web page by modifying the text in the _Elements_ tab. This does not change the content on the server, but rather on your device. As soon as you reload the page, the original content will re-appear. 

## Frameworks & Libraries:

Frameworks and Libraries have been built to speed up the development process. In most cases they have all ready solved the issues you are facing, all you need to do is implement them. 

Libraries are re-usable pieces of code, purposely built to to provide a specific functionality. A simple example is to validate an email address. Email address use a variety of technical specifications and it becomes impossible to read through and implement all those specifications by yourself. This is where a _library_ comes in handy, all the tech specs that you need are contained within a library. All you need to do is use it.

Frameworks provide a structure for you to build your application with. You can see it as a blueprint to your app. You add your own code to implement the functionality of the application. 

Frameworks use a multitude of libraries. You can also use different libraries to the ones within your framework.

![Screenshot 2022-11-24 212626](https://user-images.githubusercontent.com/67701001/203854126-57f5555b-3d25-4797-a59c-6c178bb83dd6.png)

![Screenshot 2022-11-24 212735](https://user-images.githubusercontent.com/67701001/203854221-32cbbd29-89ac-4712-8589-d3ac4dc1b67a.png)

Frameworks:
| Advantages | Disadvantages |
| ---------- | ------------- |
| Time Saving | Structure Constraints |
| Structure | Compatibility |
| Best Practice | |

Libraries:
| Advantages | Disadvantages |
| ---------- | ------------- |
| Replace Libraries | Selecting Library Set |
| | Compatibility |

## API's & Services:

API stands for Application Programming Interface. It is a set of functions and features for creating applications that access the features or data of an operating system. 

Some common API's are Browser API, REST API and Sensor-Based API.

API's are often the bridge between different components or systems.

![Screenshot 2022-11-24 213357](https://user-images.githubusercontent.com/67701001/203854748-b17c9f6f-525f-45c0-9ef8-9997ea9b8da1.png)

A REST (representational state transfer) API helps build highly efficient API's. A main function is to send and receive data to and from a centralized database. They are designed to provide the data backbone for a web client like a web page or mobile app.

These API's use endpoints to specify how different resources can be accessed. The endpoint is built into the URL when accessing the API. Once the endpoint is hit, the API performs whatever service side processing is needed to build the response. 
