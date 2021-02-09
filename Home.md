How to use:

## Setup

Clone/Download the files for this. In particular, the files you'll need will be `base.html`, `solowiki.bat` (if you are on windows. otherwise just pass the neccesary arguments directly to the python file), and `solowiki.py`.

You will need python 3 installed.

## Use

Create a folder in the directory called `wiki`. Firstly, put a square image in the wiki folder called `logo.png`. Then make your markdown files for the wiki, which should have the extension `.md`. The homepage should be called `index.md`. The genesis markdown format is specified below.

Once you have finished, run `.\solowiki logo.png index` (windows) or `python solowiki.py logo.png index` (probably other systems). This will transpile the stuff into a `bin` folder.

Ok now explanation for how the command works: basically the parameters you pass to the command are the files it will try to copy to a new "bin" folder. If you don't give an extension it will assume it's a `.md` file. If it's a markdown `.md` file it will transpile it to a `.html` webpage. Otherwise it will just copy the asset to the bin folder.

## Genesis Markdown Format

The first line specifies metadata of the page, in the format `Title | Wiki Name`. (to the left of the pipe is the title, and to the right is the wiki name).

Next is the actual markdown text. It's similar to regular markdown but with some differences. Explanation of each thing:

Each new line is a new paragraph. If you have enough blank lines (after about 2) it will start representing the extra new lines with `<br/>` tags, making further separation between things. This is pretty much unneccesary but if you want it for some reason it's there.

start with `#` to create a header
start with `##` to create a subheader
start with `###` to create a sub-subheader
start with `>` to create a blockquote
surround with `**` for bold (e.g. **this text is bold**)
surround with `''` for italic
surround with `__` for underline
use `{url|text}` to create a hyperlink
use `!{image location|alt text|size}` to create an image. The size and alt text are optional.

speechmarks are converted to quote tags. (they display as fancy speech marks)

Also indentation of lines will be lost in the html because it trims the lines. This can be solved by using `&nbsp;` at the beginning of a line (the html code for space).

And yeah you can insert html in your markdown files to display on your documentation. This isn't a security issue for documentation unless for some reason you try convert this to a wiki with anyone-can-access stuff or you let untrustworthy people edit the documentation.

## If you want accounts or an anyone-can-access system

Just use dokuwiki or mediawiki. A proper account system and stuff requires a webserver, which my project was created specifically to avoid requiring since I had a usecase where such a thing was just bloat.
