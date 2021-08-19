This is a markdown plugin that converts annotations into complex HTML objects. There are 3 types of users. The writer, the reader and the extension developer.

## Stories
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