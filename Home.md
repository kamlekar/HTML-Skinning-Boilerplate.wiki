Welcome to the HTML-Skinning-Boilerplate wiki!

The main modules inside this Boilerplate are:

- [Gulp](#gulp)
- [SVG Sprite sheet generator](#svg-sprite)
- [SASS](#sass)
- There are two types of template rendering concepts:
   - [Before runtime rendering of templates](#pre-templates) (_using gulp and nunjucks_)
   - [On runtime rendering of templates](#post-templates) (_using nunjucks js plugin and gulp_)
- [Some handy libraries](#custom-libraries)

## Gulp

[Gulp](http://gulpjs.com/) is like heart of this Boilerplate. Gulp is used here to compile sass files to css, html files to one js file, gathering all SVGs to one SVG etc.

The code is already written to gulp watch all these tasks. To watch these tasks:

- CD to `<project folder>`
- `gulp watch`

That's it! now gulp is watching for all changes.

## SVG sprite

### Introduction:

SVG spritesheet is an advanced concept compared to Image spritesheet. 

To understand more about SVG spritesheet, it is necessary to read these articles:

- [Inline SVG vs Icon Fonts](https://css-tricks.com/icon-fonts-vs-svg/)
- [An Overview of SVG Sprite Creation Techniques](https://24ways.org/2014/an-overview-of-svg-sprite-creation-techniques/)
- [Styling SVG <use> Content with CSS](http://tympanus.net/codrops/2015/07/16/styling-svg-use-content-css/)

Here is an example code which shows how to use SVG sprite sheet:

    <!DOCTYPE html>
    <html>
        <head>
            <title>SVG Example</title>
            <div style="display: none">
                <!--?xml version="1.0" encoding="UTF-8"?-->
                <svg xmlns="http://www.w3.org/2000/svg">
                    <symbol id="logo">
                        <rect x="0" y="0" width="100" height="100" fill="tomato"/>
                    </symbol>
                    <!-- Add another SVG wrapped in Symbol tag with unique ID -->
                </svg>
            </div>
            <style>
                .logo{
                    width: 100px;
                    height: 100px;
                }
            </style>
        </head>
        <body>
            <div class="logo">
                <svg><use xlink:href="#logo"></use></svg>
            </div>
        </body>
    </html>

As you can see in above, whenever a new SVG is added, we need to wrap it up in a `symbol` tag and place it inside the grouping SVG present in `head` tag. This task of adding inside `symbol` tag is implemented in this Boilerplate using gulp. Gulp watches for new SVG files and SVG file changes continuously so we don't need to worry about doing this stuff manually.

### How SVGs are grouped to one SVG?

SVGs are grouped using [gulp-svgstore](https://github.com/w0rm/gulp-svgstore) plugin. 

- First, all svg files are placed inside `bundle-svgs/` folder.
- The SVG files which need to be grouped are mentioned inside `config.json` file, under property `svg-grouping` as shown example below:

#### config.json

    {
        "svg-grouping": {
            "home":       ["logo", "edit", "delete"],
            "contact-us": ["logo", "contact", "profile"]
        }
    }

The above config settings will generate two SVG grouped files with name `home.svg` and `contact-us.svg` in `site/assets/images/` folder.

### Usage:

Based on project, we can include the Grouped SVG in two types:

- Dynamic SVG grouping: Here, the grouped SVG is included dynamically through JavaScript Ajax call. Here is the [code](https://github.com/kamlekar/HTML-Skinning-Boilerplate/blob/master/templates-pre/variables/_svg-sprite-method-one.html) which handles this. By default, the boilerplate will include SVG using this method. Here is the [code](https://github.com/kamlekar/HTML-Skinning-Boilerplate/blob/master/templates-pre/sections/_skeleton-content.html#L17) which calls this method.
- Static SVG grouping: Here, the grouped SVG is included in HTML before runtime using gulp. Here is the [code](https://github.com/kamlekar/HTML-Skinning-Boilerplate/blob/master/templates-pre/variables/_svg-sprite-method-two.html) which handles this.

## Sass

Sass is a preprocessor of CSS. You can read more about it [here](http://sass-lang.com/). Here I included sass compiler which is using [gulp-sass](https://www.npmjs.com/package/gulp-sass) plugin.

## Pre templates

Before runtime compiling of HTML templates is used to not repeat the same section of HTML again and again throughout all HTML pages.

### Example:

If the header section is common through all the pages, mention this header section in independent html file with name like `_header.html` (_prefixing underscore is necessary to state to the gulp compiler to not compile this file as a new file_)

### How to use?

Create a new file in `templates-pre` folder. Include the following skeleton structure in it.

    {% set pageName = "page-name-here" %}
    {% extends "sections/_skeleton-content.html" %}
    {% block before_head_end %}
         <!-- content which should come in head tag (page specific) like external css file links -->
    {% end block %}
    {% block content %}
         <!-- page content here ->
    {% endblock %}
    {% block before_body_end %}
         <!-- content which should come at the end of body tag (like scripts) -->
    {% endblock %}

In the above code, we are defining a variable `pageName` in which we need to mention the file name (eg: for "index.html", mention `pageName` as `index`). 

> The `pageName` variable also indicates which SVG grouped file to use.

## Post templates

Post templates concept is necessary when the information, to show inside a template, is at Server side. These type of templates require compiling on runtime using JavaScript. 

### For example:

In a project, when a user logs in, he/she must be greeted with simple message like:

    Hello {{ user_name }}!

So, JavaScript sends a request to access the username and then Server will respond with username which must be replaced in `user_name` variable. To compile this HTML template on runtime, we need to include the template plugin (_which in this case is `nunjucks`, but you can modify the boilerplate easily to include your favorite template engine_)

## Custom libraries

I created some handy libraries like

- [mini-bootstrap.scss](https://github.com/kamlekar/HTML-Skinning-Boilerplate/blob/master/sass/_mini-bootstrap.scss)
- [html.js](https://github.com/kamlekar/HTML-Skinning-Boilerplate/blob/master/site/assets/libs/html.js)

You can also include [Slimscroll](https://github.com/kamlekar/slim-scroll) plugin of mine which is not included by default (_to keep the boilerplate simple_)
