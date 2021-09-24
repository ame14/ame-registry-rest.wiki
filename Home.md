# What?
A markdown processor that lets you add extensions to your documents without losing the syntactical simplicity and version control capabilities. It also allows developers to register new extensions they've written. 

# Why?
Markdown is extremely popular and is used for documentation, note-taking, and [content management](https://content.nuxtjs.org/writing#markdown) :thinking:. It is also super simple, making it easy to learn and manage. However, Markdown is very limited when it comes to adding more sophisticated objects such as graphs and tables. People have tried to tackle this problem with generators. For example, [Table Generator](https://www.tablesgenerator.com/markdown_tables) is tool that gives you a UI to enter your data and converts into a markdown object. Other solutions such as PlantUML let you add graphs but require developers to learn a new syntax that takes away from Markdowns simplicity. 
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
## People want to do interesting things with their markdown documents
[This document](https://github.com/matiassingers/awesome-readmev) has a list of markdown documents where the writers tried to make their documents more descriptive and interesting. 

## Stories
There are 3 types of users. The writer, the reader and the extension developer.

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
**Preview mer document**
- As a writer
- I would like to preview my document
- Before I can publish it

## Where MER fits

[Currently](https://www.markdownguide.org/getting-started/#:~:text=Markdown%20applications%20use%20something%20called,a%20style%20sheet%20and%20printed.), markdown documents are parsed through a markdown application that converts the MD into HTML. The HTML is then rendered by the browser. 
![image](https://gitlab.com/Abdiidris/mer-rest/-/wikis/uploads/8317b1fa9fd2fa6ce88f969f5c2140f5/image.png)

MER will squeeze into that spot between the Markdown App and HTML. It will take the annotated markdown document and convert the annotations into HTML by juggling API calls.
![image_20_1_](https://gitlab.com/Abdiidris/mer-rest/-/wikis/uploads/35dbbb1ba8c22388805f0761b6d1d45f/image_20_1_.png)