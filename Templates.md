Templates help achieve a separation between presentation and business logic. In flask templates are written as separate files and stored in a templates folder inside the application package. To create the directory where the templates will be stored use:

`$ mkdir app/templates`

Save the templates into this directory as _.html_ files, e.g. _app/templates/index.html_ for the index template. 

For the dynamic content you need to enclose them in `{{ ... }}` sections. These placeholders represent the parts of the page that are variable and will only be known at run time.
Once we have the templates we may need to render it. Rendering is converting the template into a complete _HTML_ to do this: 
We import a function that comes with the `Flask` framework called `render_template()` 

To import we use the following statement `from flask import render_template`

The function `render_template` takes a template filename and a variable list of template arguments and returns the same template, but with all the placeholders in it replaced with actual values.

The `render_template()` function invokes the _Jinja2_ template engine that comes bundled with the `Flask` framework. Jinja2 substitutes `{{ ... }}` blocks with the corresponding values, given by the arguments provided in the `render_template()` call.

Templates can also support control statements, given inside `{% ... %}` blocks.

It is implemented as follows:

    <html>
        <head>
            {% if title %}
            <title>{{ title }} - chat_app</title>
            {% else %}
            <title>Welcome to chatting!</title>
            {% endif %}
        </head>
        <body>
            <h1>Hello, {{ value }}!</h1>
        </body>
    </html>

## Template Inheritance 
**Template inheritance** is a _Jinja2_ feature that allows you to build a base “skeleton” template that contains all the common elements of your site and defines blocks that child templates can override. It is good practice to define a base template called _base.html_ that includes a simple navigation bar and also the title logic. The template is written in file _app/templates/base.html_

A special feature is used to create a _block_ control statement which is used to define the place where the derived templates can insert themselves. Blocks are given a unique name, which derived templates can reference when they provide their content. The _extends_ statement establishes the inheritance link between the two templates, so that _Jinja2_ knows that when it is asked to render _index.html_ it needs to embed it inside _base.html_. The two templates have matching _block_ statements with name _content_, and this is how _Jinja2_ knows how to combine the two templates into one. If there is a need to create additional pages for the application they can be created as derived templates from the same _base.html _template.