****Welcome to the Flask_and_MQtt wiki!****

*******
I will start with a basic on Flask how to display a text on the browser

## _Creating the directory where your project will reside:_
Before anything create your project directory. For example

`$ mkdir chat_buddy`

## _Step 1: Creating and activating the virtual environment_

Create the virtual environment using the following command: NB:(venv is the name of the virtual environment)

`$ virtualenv venv`

Activate the virtual environment using the following command:

`$ source venv/bin/activate`

You should see your terminal look something close to this:

`(venv) $ _`

With the virtual environment active the terminal session is modified so that the Python interpreter stored in it is invoked by just typing python
 
## _Step 2: Installing flask in the virtual environment._

You install flask by typing:

`(venv) $ pip install flask`

## _Step 3: Create the directory that will host the application_

`(venv) $ mkdir app`

## _Step 4: Creating the `__init__.py` file_

In python a sub-directory that includes a `__init__.py` file is considered a package, this means it can be imported. Whenever you import a package the `__init__.py` executes and defines what symbols the package exposes to the outside world. The statement `from flask import Flask` is used to create the application object as an instance of class Flask imported from the flask package. The `__name__ ` variable passed to the `Flask` class is a Python predefined variable, it is set to the module passed here as a starting point when it needs to load associated resources. The application then imports the `routes` module. 
An aspect that maybe confusing is the use of `app` in two different places in the application, the `from app import routes` is referring to the app directory while the `app = Flask(__name__)` is a variable defined as an instance of class `Flask` in the `__init__.py` making it a member of the app package. Another confusing thing the `routes`  module is imported at the bottom, this is a workaround circular imports. The `__init__.py` goes inside the app directory
## _Step 5: The `routes` module_
The `routes.py` is stored in _app/routes.py_   it contains the _view functions_. View functions are mapped to one or more route URLs so that `Flask` knows what logic to execute when a client requests a given URL. The `@app.route` lines above view functions are _decorators_, a unique feature of the Python language. A decorator modifies the function that follows it.
## _Step 6: Defining the Flask application instance_
As an example of an application instance I have used script called `chat.py` In this we have the statement `from app import app`. To clarify this the `Flask` application instance is called `app` and is a member of the app package. You can rename the package or the variable to avoid confusion
## _Step 7: Setting the environment variable_
To set the environment variable you need to run the command
`$ export FLASK_APP=chat.py`
## _Step 8: Running the app_
To run we use the command:

`$ flask run`

You should see something like this:

    (venv) $ flask run
      * Serving Flask app "chat"
      * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)

If you go to the link your web app should be working

## Externally Visible Server
If you run the server you will notice that the server is only accessible from your own computer, not from any other in the network. This is the default because in debugging mode a user of the application can execute arbitrary Python code on your computer.

If you have the debugger disabled or trust the users on your network, you can make the server publicly available simply by adding `--host=0.0.0.0` to the command line:

    flask run --host=0.0.0.0
This tells your operating system to listen on all public IPs.
## Debug Mode

The flask script is nice to start a local development server, but you would have to restart it manually after each change to your code. That is not very nice and Flask can do better. If you enable debug support the server will reload itself on code changes, and it will also provide you with a helpful debugger if things go wrong.

To enable debug mode you can export the FLASK_DEBUG environment variable before running the server:

    $ export FLASK_DEBUG=1
    $ flask run

