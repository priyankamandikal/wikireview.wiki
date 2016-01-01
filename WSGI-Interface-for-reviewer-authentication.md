<h2>Building a simple WSGI Interface</h2>
I am going to build a simple WSGI interface in Python Flask for handling reviewer logins. I started learning the basics of Flask from the tutorial in the given link: <a href="http://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world" target="_blank">http://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world</a>. There's a Flask Web Development book by the same blogger Miguel Grinberg. I personally found that more structured and up-to-date than the blog post. I built a simple social networking application by referring this book. I 'll now move onto building the actual login system. Here I have described steps to first install Flask.
<h3><strong>Initial setup and installations:</strong></h3>
<code>I am installing pip3 since I have two versions of Python (Anaconda and 3.4) and I intend to use flask with python3.</code>
<pre><code>sudo apt-get install python3-pip
sudo pip3 install virtualenv</code></pre>
Create a directory called wikireview. This will be the project directory and will host the entire codebase. Initialize a git repository here. You can refer to <a href="https://priyankamandikal.wordpress.com/2015/12/27/git-and-github-for-newbies/">this</a> article for help using git. Next, create a virtual environment called venv (you could give it any other name).
<pre>virtualenv venv</pre>
By now you would have had folder named <code>flask</code> that contains a complete Python environment ready to be used for this project.

Activate the virtual environment using:
<pre>source venv/bin/activate</pre>
Install all the dependencies that will be needed for building the login system.
<pre>$ pip install flask
$ pip install flask-script
$ pip install flask-bootstrap
$ pip install flask-moment
$ pip install flask-wtf
$ pip install flask-sqlalchemy
$ pip install flask-migrate
$ pip install flask-mail
$ pip install flask-login</pre>
Create a gitignore file using
<pre>$ touch .gitignore</pre>
Populate it with the contents of gitignore file <a href="https://github.com/priyankamandikal/wikireview/blob/master/.gitignore" target="_blank">here</a>.
<h3><strong>Commit 1 - Basic app structure</strong></h3>
In the first commit, I created a basic structure of the app that looks something like this:
<pre>|-wikireview
    |-app/
        |-main
            |-__init__.py
            |-errors.py
            |-views.py
        |-static
            |-wikireview.ico
        |-templates/
            |-404.html
            |-500.html
            |-base.html
            |-index.html
        |-__init__.py
    |-config.py
    |-manage.py</pre>
I have not added the database initialization as yet. This will be done in a later commit.

This commit is just for setting up the basic app structure and displaying a welcome message on the screen when launched.

config.py - contains all the app configurations along with development, testing and production configuration settings

manage.py - launch script

app/__init__.py - app initializations and imports necessary blueprints

app/main/__init__.py - main blueprint

app/main/errors.py - view for rendering error pages, calls respective html pages

app/main/views.py - for calling index.html

app/static/wikireview.ico - icon for the site

app/templates/404.html - page not found error page

app/templates/500.html - error page for unhandled exceptions

app/templates/base.html - base html extending from bootstrap/base.html

app/templates/index.html - Home page, displays welcome message

The app can be tested by typing the following command:
<pre>$ python manage.py runserver</pre>
The code for this commit can be found <a href="https://github.com/priyankamandikal/wikireview/commit/e73fa6881a6c04f112acf44eb29b7c33e968e5ff" target="_blank">here</a>.
<h3><strong>Commit 2 - Creating the database</strong></h3>
In this commit I added the database design. For the login version, I have added just one table for reviewers. It contains id, email, username, password_hash, confirmed, agreement, and reputation. 'id' is automatically generated every time a new user registers. Since I 'll be using password hashing functionality from the Werkzeug package for security, only the encrypted password hashes will be stored in the database, not the actual passwords themselves. 'confirmed' column is a Boolean for the reviewer to confirm the account once he/she registers. 'agreement' and 'reputation' are floating points which range from 0-100 that hold the reviewer's agreement and reputation score respectively. More will be discussed on these in the later sections.

The Reviewer model was stored in models.py. I have used the SQLAlchemy ORM for constructing the database. It uses a class based approach in creating SQLite databases. In the configuration settings,  I have specified three different databases which will be used in the development, testing and production stages. Now, we'll be building the development database. For that execute the following commands:
<pre>$ python manage.py db init
$ python manage.py db migrate -m "initial migration"
$ python manage.py db upgrade</pre>
This should now create 'data-dev.sqlite' and a 'migrations' folder. The flask-migrate package is used for this purpose. You can think of it as a version control system for the database. Otherwise, every time we need to update a table, we would have to delete the earlier table. This is where flask-migrate comes in handy. It uses the underlying Alembic package written for SQLAlchemy, that keeps track of changes in the database.

I also modified manage.py to add make_shell_context that registers the application, db instances and models so that they are automatically imported into the shell.

You can now check if the app and database have been created using:
<pre>$ python manage.py shell
&gt;&gt;&gt;app
&lt;Flask 'app'&gt;
&gt;&gt;&gt;db
&gt;&gt;&gt;SQLAlchemy engine='sqlite:////.../wikireview/data-dev.sqlite'&gt;
&gt;&gt;&gt;Reviewer
&lt;class 'app.models.Reviewer'&gt;
&gt;&gt;&gt;Reviewer.query.all()
[]</pre>
The code for this commit can be found <a href="https://github.com/priyankamandikal/wikireview/commit/a45e1e92d60b33cb4aa45fa24a891d1f47664c9c" target="_blank">here</a>.
<h3><strong>Commit 3 -  Adding basic tests</strong></h3>
I wrote test cases to check if the app  is created and is testing. These test cases were added in a file called test_basics.py inside a folder called tests. I also modified manage.py to create a test instance to run these tests.

You can run these tests by typing the following into the terminal:
<pre>$ python manage.py test</pre>
The code can be viewed <a href="https://github.com/priyankamandikal/wikireview/blob/master/tests/test_basics.py" target="_blank">here</a>.
<h3><strong>Commit 4 - Password hashing and authentication blueprint creation</strong></h3>
I next began working on the authentication system.

models.py - Implemented password hashing using Werkzeug

tests/test_reviewer_model.py - wrote test cases for password setting, denial for reading password directly, password verification, and checking for random password salts.

app/auth/__init__.py - Created an authentication blueprint

app/auth/views.py - view for rendering login.html

app/templates/auth/login.html - login page

app/__init__.py - added the auth blueprint

The code for this commit can be found <a href="https://github.com/priyankamandikal/wikireview/commit/06a20a895b1d9e5c9e0a0ab1d1c3b1a18bbfcc05" target="_blank">here</a>.