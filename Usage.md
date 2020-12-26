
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