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