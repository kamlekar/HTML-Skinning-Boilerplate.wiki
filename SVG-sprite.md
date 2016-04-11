## Introduction:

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

## How SVGs are grouped to one SVG?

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

## Usage:

Based on project, we can include the Grouped SVG in two types:

- Dynamic SVG grouping: Here, the grouped SVG is included dynamically through JavaScript Ajax call. Here is the [code](https://github.com/kamlekar/HTML-Skinning-Boilerplate/blob/master/templates-pre/variables/_svg-sprite-method-one.html) which handles this. By default, the boilerplate will include SVG using this method. Here is the [code](https://github.com/kamlekar/HTML-Skinning-Boilerplate/blob/master/templates-pre/sections/_skeleton-content.html#L17) which calls this method.
- Static SVG grouping: Here, the grouped SVG is included in HTML before runtime using gulp. Here is the [code](https://github.com/kamlekar/HTML-Skinning-Boilerplate/blob/master/templates-pre/variables/_svg-sprite-method-two.html) which handles this.