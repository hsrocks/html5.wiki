# Introduction

HTML 5 is the **latest version of HTML** which brings some new elements and attributes to allow developers to make their documents more easily understood by other systems (especially search engines!), display data more uniquely, and take on some of the load that has required complex JavaScript or browser plug-ins like Flash and Silverlight to handle. 

> HTML 5 was release in 2014 

So basically before going into HTML5 let us understand that : 

> HTML is the language used for creating web documents. It is not a programming language, but rather a language that identifies the meaning, purpose, and structure of text within a document. 

# Features of HTML 5

* **Semantic Elements** - Sementic elements are those which gives the document some meaning as compared to those which just look a certain way but does not give developer a context .A semantic element clearly describes its meaning to both the browser and the developer. Eg. `<header>`,`<footer>`,`<article>`,`<section>`,`<main>`,`<aside>` 

* **New Doctype and Charset** - In html5 , defining the doctype is was easier. We can do like : 

```
<!DOCTYPE html>
```
HTML5 uses **UTF-8** and you define it with just one meta tag:

<meta charset="UTF-8">

> UTF-8 is default character encoding in HTML 5

* **New Form Type** : Apart from the existing form input types . HTML 5 also support following other form input types : 

1. datetime-local
2. date
3. month
4. week
5. time
6. number
7. range
8. email
9. url

* **Graphic Elements** : Earlier HTML supported displaying the existing image files . But now with the help of HTML5 element like `<canvas>` ; it provides rich set of APIs for in-browser drawing and graphics capabilities . These are the tags provided for enabling graphic capability : 

1. `<canvas>`
2. `<svg>`

* **Multimedia Elements** - HTML5 has two elements ; `<audio>` and `<video>` , for embedding audio and video files into a web page. Earlier we have to use external plugins like flash , Silverlight etc to get media to be played but now instead of using 3rd party support we can use HTML element to do that. 

# Few HTML5 elements

## `<Header>` : 

Similar to `<div>` tag ; it also does not do anything but its a container for heading section of page or heading section of article . It can contain website branding, navigation elements etc.

## `<Footer>` : 

Similar to `<div>` tag ; it also does not do anything but its a container for footer section of page or footer section of article . It will mainly contain the copyright info or author info.

>  Refer to header-footer.html : https://github.com/hsrocks/html5

 ## `<section>` And `<article>` : 

The `<article>` and `<section>` tags are two more semantic tags that help boost up the search engine visibility .Articles can be composed of multiple sections, and a section can have multiple articles. For example 

>  if you are looking at a blog, the front page might have a section for the listing of all the posts, and each post would be an article with a section for the actual post and another for comments.

> In the newspaper ; their are various sport articles in the sport section, may have a score section in each article. 

> Refer example article-section.html on : https://github.com/hsrocks/html5

## Input types

In HTML5 their are lot of additional input types like 

* email - Allows user to enter and edit an email address and also check if their is invalid email format

> <input id="email" type="email">

* search - Search are very similar to those of type text, except that they are intended for performing search.

> Difference between search and text type comes into picture in terms of the way the browser is handling . Some browser shows the cross symbol to remove the search query and some browser saves the search history and provide the suggestion based on previous searches

* color : 

color provide a interface that lets a user specify a color, either by using a visual color picker interface or by entering the color into a text field in "#rrggbb" hexadecimal format. Only simple colors (with no alpha channel) are allowed.

* file : 

<input> elements with type="file" let the user to select files from their device storage. Once chosen, the files can be uploaded to a server using form submission, or manipulated using JavaScript code and the File API.

> Note : Their are lot of other input types like tel, datetime-local,time etc that are in beta phase and most browser does not support them and will take them in normal text input mostly.

> Refer to example input-type.html : https://github.com/hsrocks/html5

## `<output>` : 

The output tag allows to generate the result dynamically using the javascript. It has a value attribute that allows to assign the value using the javascript

## `<progress>` and `<meter>`

The `<progress>` tag represents the progress of a task and also for task like searching db that has unknown duration whereas `<meter>` tag on other hand is for gauges and measurements of value (thermometers, quantity used, etc.).They perform pretty much do the same job just the semantic is different

> Refer to example https://github.com/hsrocks/html5/blob/master/output-progress-meter.html

## `<video>` and `<audio>`

The `<audio>` tag defines sound, like music or other audio streams. Currently, there are 3 supported file formats for the `<audio>` element: MP3, Wav, and Ogg .The `<video>` tag specifies video, like a movie clip or other video streams.There are 3 supported video formats for the <video> element: MP4, WebM, and Ogg
 
> IE version 8 and below does not support it

