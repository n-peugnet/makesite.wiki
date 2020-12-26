## Principles

Makesite is a static-site-generator based on a mere Makefile.
The content of the website must be located in a directory called `pages`.
The result of the compilation will be located in the `public` directory.
During the compilation, Makesite will keep intermediate files in the `build`
directory. This way it does not have to recompile everything on each call.
Lastly the `templates` directory contains the view and layout files in their
respective folders.

Here is a summary of the tree structure's directories:

    .
    ├── Makefile                This file
    ├── build                   Intermediate build files
    ├── pages                   Pages content
    ├── public                  Public website root
    └── templates
        ├── layout              Layout files
        └── view                View files

In the `pages` directory, *every folder is a page*. Thus, a *page's URL is its
path*. The content of a page is rendered from every `.md` and `.html` and
image files it contains, to which a list of the subpages is appended.

There is only one exception to this principle: each page can have a special
`assets` folder. Every `*.js`, `*.css` files and the `favicon.*` it contains
are automatically added to the associated page and all of its children.
This folder can also be used to store images that won't be automatically
included in the content.

Each page can contain a `config` file to override the default variables. Here
is a sample page's `config` file containing all the variables you can define
inside (all of them are optional):

    title = Home
    layout = page
    view = list
    date = 1607360120
    keywords = makefile,static-site-generator
    description = Home page of the Makesite's website

There is a "root `config` file" at the same level as this file that contains
the website's global configuration. Here are the variables that can be set
inside (all of them are optional):

    sitename = Makesite
    scheme = https
    domain = club1.fr
    basepath = some/sub/folder
    authorname = nicolas
    authoremail = nicolas@club1.fr
    layout = custom
    view = title
    dateformat = %d/%m/%y
    imagesext = png|gif

It is possible to add tags to a page by adding each of them in a new line of
its `tags` file. These tags will replace the `{{tags}}` portion of the layout
and provides another way to browser the website.
An atom/rss feed is generated for each tag and made autodiscoverable.

## Dependencies

Makesite requires the following programs to be in the PATH:
- make <https://www.gnu.org/software/make/> (obviously)
- coreutils <https://www.gnu.org/software/coreutils/>
- sed <https://www.gnu.org/software/sed/>

These programs are optional dependencies for some features to work properly:
- cmark <https://github.com/commonmark/cmark> for markdown files rendering.

## Tutorial

Download the latest version of this file in an empty directory and run it:

    wget https://github.com/n-peugnet/makesite/raw/master/Makefile
    make

This will create the base directory structure detailled above and the first
page of your website: `index.html` in the `public` directory. To browse the
website you will have to make it accessible with a webserver.
To add content to the home page you can add an `.html` file in the `pages`
folder then run once again:

    make

You can also add new directories in `pages` to create new pages.
Makesite will automatically add links in the parent page and breadcrumbs to
every pages to make your website fully navigable.
For this feature to work properly you will have to set the `basepath` variable
accordingly.

If you deleted some files from the `pages` directory, then its better to run:

    make clean
    make

This will ensure that the deleted content is removed from your website.

## Customization

It is of course possible to customize the website created by a great extent.
Any number of templates can be added in their respective folder and used in
specific pages or all of them using the `layout` and `view` variables of the
according `config` file.

Styles can also be easily defined for one or a set of pages by adding `.css`
files in the `assets` folders.

## Limitations

A static-site-generator based on a Makefile is not really the sanest idea.
This is why Makesite has some serious limitations. Here is the full list:
- The ` ` character is not allowed in any file or folder name (and the use
  of any special character is strongly discouraged). Instead you can use the
  character `_` which will be converted to space in the default title.
- The `$` character must be written `$$` in `config` files not to be
  interpreted as a variable in Makesite.
- The name `assets` is reserved and cannot be used as a page name.

## Developement

Code style:
- Tab is 8 spaces.
- Max width is 80 columns.
- configurable variables are [a-z] other variables are SCREAMING_SNAKE_CASE.
Here is a special target to get developers started:

    make dev