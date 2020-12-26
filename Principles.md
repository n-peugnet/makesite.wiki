# Basics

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

## Configuration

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

## Tags

It is possible to add tags to a page by adding each of them in a new line of
its `tags` file. These tags will replace the `{{tags}}` portion of the layout
and provides another way to browser the website.
An atom/rss feed is generated for each tag and made autodiscoverable.
