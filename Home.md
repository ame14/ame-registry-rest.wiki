
## What?
A markdown extension registry that lets you add sophisticated objects to your documents without losing the syntactical simplicity and version control capabilities. It also allows developers to register new extensions they've written. 

## Why?

### Extreme limitation
Markdown is very popular and is used for documentation, note-taking, and [content management](https://content.nuxtjs.org/writing#markdown) :thinking:. It is also super simple, making it easy to learn and manage. However, Markdown is very limited when it comes to adding more sophisticated objects such as graphs and tables. People have tried to tackle this problem with generators. For example, [Table Generator](https://www.tablesgenerator.com/markdown_tables) is a tool that gives you a UI to enter your data and then converts it into a Markdown object. Other solutions such as PlantUML let you add graphs but require developers to learn a new syntax that takes away from Markdowns simplicity. Here is an example of the syntax required for a simple sequence diagram: 

```
sequenceDiagram
    participant Alice
    participant Bob
    Alice->>John: Hello John, how are you?
    loop Healthcheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts <br/>prevail!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!
```
### People want to do interesting things with their markdown documents
[This document](https://github.com/matiassingers/awesome-readme) has a list of markdown documents where the writers tried to make their documents more descriptive and interesting. However, they cannot go beyond screenshots, gifs, and links to their objects. When presented as screenshots, objects such as graphs become hard to read and interactivity is thrown out the window.  Surprisingly, these small steps towards a more sophisticated document have had dramatic effects on the document's readability. For example, [awesome-readme](https://github.com/dec0dOS/amazing-github-template/blob/main/README.md) has a simple header which in the document required HTML tags and imports. See below

```HTML
<h1 align="center">
  <a href="https://github.com/dec0dOS/amazing-github-template">
    <img src="{{cookiecutter.repo_slug}}/docs/images/logo.svg" alt="Logo" width="125" height="125">
  </a>
</h1>

<div align="center">
  Amazing GitHub Template - Sane defaults for your next project!
  <br />
  <br />
  <a href="https://github.com/dec0dOS/amazing-github-template/issues/new?assignees=&labels=bug&template=01_BUG_REPORT.md&title=bug%3A+">Report a Bug</a>
  ·
  <a href="https://github.com/dec0dOS/amazing-github-template/issues/new?assignees=&labels=enhancement&template=02_FEATURE_REQUEST.md&title=feat%3A+">Request a Feature</a>
  .
  <a href="https://github.com/dec0dOS/amazing-github-template/discussions">Ask a Question</a>
</div>

<div align="center">
<br />
```
### Current extensions are limited
[Hall of fame](https://github.com/sourcerer-io/hall-of-fame#readme) is a great example of the kind of extensions that AME will enable. It is an image tag that is updated every hour with info about contributors and their level of contribution. Currently, the resulting object is just an image with a list of profile pictures. AME would take extensions such as this to the next level. For example, a user would be able to hover over one of the profile pictures to view the contributor's username, recent contributions...

### AME approach
Advanced markdown extensions will give users the ability to add any object available without taking away from Markdown's simplicity. They will not need to add HTML syntax or screenshots to show a graph. Also, users will not need to learn new syntax. Instead, they will be presented with a graphical UI to create their objects and then simply insert the annotation wherever they want that object. 

Find extension ---> Create it using GUI ---> add generated annotation to document

## Stories
There are 3 types of users. The writer, the reader, and the extension developer.

**Browse extensions**
- As a writer
- I would like to be able to browse extensions
- So I can find the extension to use in my document
---
**Read documents**
- As a reader
- I want to be able to view the fully rendered HTML document
- So I can consume the writer's content
---
**Add user extension info**
- As an extension developer
- I want to be able to add information about my extension
- So editors who are browsing can decide whether this extension is right for them
---
**Register extension**
- As an extension manager
- I want to add my extension API details
- So the preprocessor can call the interpreter when it finds a document that uses my extension
---
**Preview MER document**
- As a writer
- I would like to preview my document
- Before I can publish it

## Where MER fits

[Currently](https://www.markdownguide.org/getting-started/#:~:text=Markdown%20applications%20use%20something%20called,a%20style%20sheet%20and%20printed.), markdown documents are parsed through a markdown application that converts the MD into HTML. The HTML is then rendered by the browser. 
![image](https://gitlab.com/Abdiidris/mer-rest/-/wikis/uploads/8317b1fa9fd2fa6ce88f969f5c2140f5/image.png)

MER will squeeze into that spot between the Markdown App and HTML. It will take the annotated markdown document and convert the annotations into HTML by juggling API calls.
![image_20_1_](https://gitlab.com/Abdiidris/mer-rest/-/wikis/uploads/35dbbb1ba8c22388805f0761b6d1d45f/image_20_1_.png)