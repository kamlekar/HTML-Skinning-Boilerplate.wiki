Before runtime compiling of HTML templates is used to not repeat the same section of HTML again and again throughout all HTML pages.

## Example:

If the header section is common through all the pages, mention this header section in independent html file with name like `_header.html` (_prefixing underscore is necessary to state to the gulp compiler to not compile this file as a new file_)

## How to use?

Create a new file in `templates-pre` folder. Include the following skeleton structure in it.

    {% set pageName = "page-name-here" %}
    {% extends "sections/_skeleton-content.html" %}
    {% block include_header %}
         <!-- content which should come in head tag (page specific) like external css file links -->
    {% end block %}
    {% block content %}
         <!-- page content here ->
    {% endblock %}
    {% block include_footer %}
         <!-- content which should come at the end of body tag (like scripts) -->
    {% endblock %}

In the above code, we are defining a variable `pageName` in which we need to mention the file name (eg: for "index.html", mention `pageName` as `index`). 

> The `pageName` variable also indicates which SVG grouped file to use.