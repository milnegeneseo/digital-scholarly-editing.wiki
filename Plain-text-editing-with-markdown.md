## Plain text editors

A **plain text editor** is an application that allows you to create files that contain *only text*. These files don't contain hidden code that causes the text to be formatted in a particular way on your screen. 

Hidden code of this sort operates behind the scenes in files created using word-processing software applications such as Microsoft Word or Google Docs. When you go to use the content of these files for other purposes --- for display on a web page, for example --- the hidden code usually comes along for the ride, potentially creating problems.

We want to write our modules for *Digital Scholarly Editing* using plain text so that the files will display as expected on the web, be easily transformable into other file formats such as HTML or XML, and be easily ported from our GitHub repository into other platforms, such as a learning management system.

Your Mac (if that's what you're using) has a plain text editor built into it called *TextEdit*. TextEdit will work fine for writing our module content, but it's not as convenient as some other text editors, mainly because it doesn't provide syntax highlighting. More about that below.

If you use TextEdit, be sure that you've set your preferences in the application so that your files really *are* in plain text. By default these days, TextEdit will want to show you files in "rich text format," so you'll need to change that. If your editing window is showing you the option to make text bold, italic, etc., you're not looking at plain text.

A better option is the free-trial version of [BBEdit](https://www.barebones.com/products/bbedit/). You might also give [Atom](https://atom.io) a try. 

Atom is cross-platform, so it's also a good choice if you're working in Windows. Like MacOS, Windows has its own built-in text editor, and like TextEdit, the Windows editor, *Notepad*, will do just fine for working on our modules. But it, too, lacks syntax highlighting. Syntax highlighting will be a big help because our plain text files will need to contain formatting of *some* kind, and we'll get that formatting by marking up our text using a simple syntax known as ...

## Markdown

The page you're looking at is formatted with headings, words in bold and italic text, and links. Where does the formatting come from?

In the plain text editor used to compose the page, BBEdit, the first part of the page was written like this:

```
## Plain text editors

A **plain text editor** is an application that allows you to create files that contain *only text*. These files don't contain hidden code that causes the text to be formatted in a particular way on your screen.
```

The Markdown convention for a level-two heading is `##` followed by a space followed by the text of the heading. Putting two asterisks on each side of a string of text is the convention for bold text. A single asterisk on either side of a string is the convention for italics.

GitHub reads this Markdown and renders it in your browser in HTML.

You can find a good quick introduction to Markdown from its creator, Jon Gruber, [here](https://daringfireball.net/projects/markdown/basics).

In the years since Gruber first created Markdown, developers have taken the original code in a few different directions, resulting in different Markdown "flavors." You can learn about the specific conventions of GitHub-flavored Markdown [here](https://help.github.com/en/articles/basic-writing-and-formatting-syntax).

One last thing: When you create files using Markdown, you'll need to attach the proper extension to them. Your filename should look like `my-great-file.md` or `my-great-file.markdown`. Attaching this extension will tell GitHub what to do with the file --- i.e., turn it into HTML --- and will also prompt your text editor to highlight your Markdown syntax (characters like `##` and `*`) in a color different from your content text, so you can easily tell syntax and text apart from each other.


