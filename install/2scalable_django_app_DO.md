## scalabe django app with digital ocean managed database

<div class="content-body tutorial-content" data-growable-markdown="">
      
      <h3 id="introduction">Introduction</h3>

<p><a href="https://www.djangoproject.com/">Django</a> is a powerful web framework that can help you get your Python application or website off the ground quickly. It includes several convenient features like an <a href="https://en.wikipedia.org/wiki/Object-relational_mapping">object-relational mapper</a>, a Python API, and a customizable administrative interface for your application. It also includes a <a href="https://docs.djangoproject.com/en/2.1/topics/cache/">caching framework</a> and encourages clean app design through its <a href="https://docs.djangoproject.com/en/2.1/topics/http/urls/">URL Dispatcher</a> and <a href="https://docs.djangoproject.com/en/2.1/topics/templates/">Template system</a>. </p>

<p>Out of the box, Django includes a minimal web server for testing and local development, but it should be paired with a more robust serving infrastructure for production use cases. Django is often rolled out with an Nginx web server to handle static file requests and HTTPS redirection, and a <a href="https://gunicorn.org/">Gunicorn</a> WSGI server to serve the app. </p>

<p>In this guide, we will augment this setup by offloading static files like Javascript and CSS stylesheets to DigitalOcean Spaces, and optionally delivering them using a <strong>C</strong>ontent <strong>D</strong>elivery <strong>N</strong>etwork, or CDN, which stores these files closer to end users to reduce transfer times. We’ll also use a DigitalOcean <a href="https://www.digitalocean.com/products/managed-databases/">Managed PostgreSQL database</a> as our data store to simplify the data layer and avoid having to manually configure a scalable PostgreSQL database.</p>

<div name="prerequisites" data-unique="prerequisites"></div><h2 id="prerequisites">Prerequisites</h2>

<p>Before you begin with this guide, you should have the following available to you:</p>

<ul>
<li>A fresh Ubuntu 18.04 server instance with a basic firewall and a non-root user with <code>sudo</code> privileges configured. You can learn how to set this up by running through the <a href="https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04">Initial Server Setup with Ubuntu 18.04</a>.</li>
<li>A DigitalOcean Managed PostgreSQL Cluster. To learn how to create a cluster, consult the DigitalOcean <a href="https://www.digitalocean.com/docs/databases/how-to/clusters/create/">Managed Databases product documentation</a>.</li>
<li>A DigitalOcean Space to store your Django project’s static files and set of Access Keys for this Space. To learn how to create a Space, consult the <a href="https://www.digitalocean.com/docs/spaces/how-to/create/">How to Create Spaces</a> product documentation, and to learn how to create Access Keys for Spaces, consult <a href="https://www.digitalocean.com/docs/spaces/how-to/administrative-access/#access-keys">Sharing Access to Spaces with Access Keys</a>.</li>
<li>Nginx installed, secured, and configured on your server to work with a domain name of your choosing. For more information on setting up A records and securing your Nginx installation using <a href="https://letsencrypt.org/">Let’s Encrypt</a>, please see <a href="https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04">How To Secure Nginx with Let’s Encrypt on Ubuntu 18.04</a>.</li>
</ul>

<div name="step-1-—-installing-packages-from-the-ubuntu-repositories" data-unique="step-1-—-installing-packages-from-the-ubuntu-repositories"></div><h2 id="step-1-—-installing-packages-from-the-ubuntu-repositories">Step 1 — Installing Packages from the Ubuntu Repositories</h2>

<p>To begin, we’ll download and install all of the items we need from the Ubuntu repositories.  We’ll use the Python package manager <code>pip</code> to install additional components a bit later.</p>

<p>We need to first update the local <code>apt</code> package index and then download and install the packages.</p>

<p>In this guide, we’ll use Django with <strong>Python 3</strong>. To install the necessary libraries, log in to your server and type:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo apt update
</li><li class="line" prefix="$">sudo apt install python3-pip python3-dev libpq-dev curl postgresql-client
</li></ul></code></pre>
<p>This will install <code>pip</code>, the Python development files needed to build Gunicorn, the libpq header files needed to build the <a href="http://initd.org/psycopg/"><code>Pyscopg</code></a> PostgreSQL Python adapter, and the PostgreSQL command-line client.</p>

<p>Hit <code>Y</code> and then <code>ENTER</code> when prompted to begin downloading and installing the packages.</p>

<p>Next, we’ll configure the database to work with our Django app.</p>

<div name="step-2-—-creating-the-postgresql-database-and-user" data-unique="step-2-—-creating-the-postgresql-database-and-user"></div><h2 id="step-2-—-creating-the-postgresql-database-and-user">Step 2 — Creating the PostgreSQL Database and User</h2>

<p>We’ll now create a database and database user for our Django application.</p>

<p>To begin, grab the <strong>Connection Parameters</strong> for your cluster by navigating to <strong>Databases</strong> from the <a href="https://cloud.digitalocean.com/">Cloud Control Panel</a>, and clicking into your database. You should see a <strong>Connection Details</strong> box containing some parameters for your cluster. Note these down.</p>

<p>Back on the command line, log in to your cluster using these credentials and the <code>psql</code> PostgreSQL client we just installed:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">psql -U <span class="highlight">username</span> -h <span class="highlight">host</span> -p <span class="highlight">port</span> -d <span class="highlight">database</span> -set=sslmode=require
</li></ul></code></pre>
<p>When prompted, enter the password displayed alongside the Postgres username, and hit <code>ENTER</code>.</p>

<p>You will be given a PostgreSQL prompt from which you can manage the database.</p>

<p>First, create a database for your project called <code>polls</code>:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="defaultdb=>">CREATE DATABASE polls;
</li></ul></code></pre>
<p><span class="note"><strong>Note:</strong> Every Postgres statement must end with a semicolon, so make sure that your command ends with one if you are experiencing issues.<br></span></p>

<p>We can now switch to the <code>polls</code> database:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">\c polls;
</li></ul></code></pre>
<p>Next, create a database user for the project.  Make sure to select a secure password:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="polls=>">CREATE USER <span class="highlight">myprojectuser</span> WITH PASSWORD '<span class="highlight">password</span>';
</li></ul></code></pre>
<p>We’ll now modify a few of the connection parameters for the user we just created. This will speed up database operations so that the correct values do not have to be queried and set each time a connection is established.</p>

<p>We are setting the default encoding to <code>UTF-8</code>, which Django expects. We are also setting the default transaction isolation scheme to “read committed”, which blocks reads from uncommitted transactions. Lastly, we are setting the timezone. By default, our Django projects will be set to use <code>UTC</code>. These are all recommendations from <a href="https://docs.djangoproject.com/en/2.0/ref/databases/#optimizing-postgresql-s-configuration">the Django project itself</a>.</p>

<p>Enter the following commands at the PostgreSQL prompt:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="polls=>">ALTER ROLE <span class="highlight">myprojectuser</span> SET client_encoding TO 'utf8';
</li><li class="line" prefix="polls=>">ALTER ROLE <span class="highlight">myprojectuser</span> SET default_transaction_isolation TO 'read committed';
</li><li class="line" prefix="polls=>">ALTER ROLE <span class="highlight">myprojectuser</span> SET timezone TO 'UTC';
</li></ul></code></pre>
<p>Now we can give our new user access to administer our new database:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="polls=>">GRANT ALL PRIVILEGES ON DATABASE polls TO <span class="highlight">myprojectuser</span>;
</li></ul></code></pre>
<p>When you are finished, exit out of the PostgreSQL prompt by typing:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="polls=>">\q
</li></ul></code></pre>
<p>Your Django app is now ready to connect to and manage this database.</p>

<p>In the next step, we’ll install <code>virtualenv</code> and create a Python virtual environment for our Django project. </p>

<div name="step-3-—-creating-a-python-virtual-environment-for-your-project" data-unique="step-3-—-creating-a-python-virtual-environment-for-your-project"></div><h2 id="step-3-—-creating-a-python-virtual-environment-for-your-project">Step 3 — Creating a Python Virtual Environment for your Project</h2>

<p>Now that we’ve set up our database to work with our application, we’ll create a Python virtual environment that will isolate this project’s dependencies from the system’s global Python installation.</p>

<p>To do this, we first need access to the <code>virtualenv</code> command. We can install this with <code>pip</code>.</p>

<p>Upgrade <code>pip</code> and install the package by typing:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo -H pip3 install --upgrade pip
</li><li class="line" prefix="$">sudo -H pip3 install virtualenv
</li></ul></code></pre>
<p>With <code>virtualenv</code> installed, we can create a directory to store our Python virtual environments and make one to use with  the Django <code>polls</code> app.</p>

<p>Create a directory called <code>envs</code>  and navigate into it:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">mkdir envs
</li><li class="line" prefix="$">cd envs
</li></ul></code></pre>
<p>Within this directory, create a Python virtual environment called <code>polls</code> by typing:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">virtualenv polls
</li></ul></code></pre>
<p>This will create a directory called <code>polls</code> within the <code>envs</code> directory.  Inside, it will install a local version of Python and a local version of <code>pip</code>.  We can use this to install and configure an isolated Python environment for our project.</p>

<p>Before we install our project’s Python requirements, we need to activate the virtual environment.  You can do that by typing:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">source polls/bin/activate
</li></ul></code></pre>
<p>Your prompt should change to indicate that you are now operating within a Python virtual environment.  It will look something like this: <code>(polls)<span class="highlight">user</span>@<span class="highlight">host</span>:~/<span class="highlight">envs</span>$</code>.</p>

<p>With your virtual environment active, install Django, Gunicorn, and the <code>psycopg2</code> PostgreSQL adaptor with the local instance of <code>pip</code>:</p>

<p><span class="note"><strong>Note:</strong> When the virtual environment is activated (when your prompt has <code>(polls)</code> preceding it), use <code>pip</code> instead of <code>pip3</code>, even if you are using Python 3. The virtual environment’s copy of the tool is always named <code>pip</code>, regardless of the Python version.<br></span></p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">pip install django gunicorn psycopg2-binary
</li></ul></code></pre>
<p>You should now have all of the software you need  to run the Django <code>polls</code> app. In the next step, we’ll create a Django project and install this app. </p>

<div name="step-4-—-creating-the-polls-django-application" data-unique="step-4-—-creating-the-polls-django-application"></div><h2 id="step-4-—-creating-the-polls-django-application">Step 4 — Creating the Polls Django Application</h2>

<p>We can now set up our sample application. In this tutorial, we’ll use the Polls demo application from  the <a href="https://docs.djangoproject.com/en/2.1/intro/tutorial01/">Django documentation</a>. It consists of a public site that allows users to view polls and vote in them, and an administrative control panel that allows the admin to modify, create, and delete polls.</p>

<p>In this guide, we’ll skip through the tutorial steps, and simply clone the final application from the DigitalOcean Community <a href="https://github.com/do-community/django-polls">django-polls repo</a>.</p>

<p>If you’d like to complete the steps manually, create a directory called <code>django-polls</code> in your home directory and navigate into it:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">cd
</li><li class="line" prefix="(polls) $">mkdir django-polls
</li><li class="line" prefix="(polls) $">cd django-polls
</li></ul></code></pre>
<p>From there, you can follow the <a href="https://docs.djangoproject.com/en/2.1/intro/tutorial01/">Writing your first Django app</a> tutorial from the official Django documentation. When you’re done, skip to <a href="https://www.digitalocean.com/community/tutorials/how-to-set-up-a-scalable-django-app-with-digitalocean-managed-databases-and-spaces#step-5-%E2%80%94-adjusting-the-app-settings">Step 5</a>.</p>

<p>If you just want to clone the finished app, navigate to your home directory and use <code>git</code> to clone the <a href="https://github.com/do-community/django-polls">django-polls repo</a>:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">cd
</li><li class="line" prefix="(polls) $">git clone https://github.com/do-community/django-polls.git
</li></ul></code></pre>
<p><code>cd</code> into it, and list the directory contents:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">cd django-polls
</li><li class="line" prefix="(polls) $">ls
</li></ul></code></pre>
<p>You should see the following objects:</p>
<pre class="code-pre "><code langs=""><div class="secondary-code-label " title="Output">Output</div>LICENSE  README.md  manage.py  mysite  polls  templates
</code></pre>
<p><code>manage.py</code> is the main command-line utility used to manipulate the app. <code>polls</code> contains the <code>polls</code> app code, and <code>mysite</code> contains project-scope code and settings. <code>templates</code> contains custom template files for the administrative interface. To learn more about the project  structure and files, consult <a href="https://docs.djangoproject.com/en/2.1/intro/tutorial01/#creating-a-project">Creating a Project</a> from the official Django documentation.</p>

<p>Before running the  app, we need to adjust its default settings and connect it to our database.</p>

<div name="step-5-—-adjusting-the-app-settings" data-unique="step-5-—-adjusting-the-app-settings"></div><h2 id="step-5-—-adjusting-the-app-settings">Step 5 — Adjusting the App Settings</h2>

<p>In this step, we’ll modify the Django project’s default configuration to increase security, connect Django to our database, and collect static files into a local directory.</p>

<p>Begin by opening the settings file in your text editor:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">nano ~/django-polls/mysite/settings.py
</li></ul></code></pre>
<p>Start by locating the <code>ALLOWED_HOSTS</code> directive.  This defines a list of the addresses or domain names that you want to use to connect to the Django instance.  An incoming request with a <strong>Host</strong> header not in this list will raise an exception.  Django requires that you set this to prevent a <a href="https://docs.djangoproject.com/en/2.1/topics/security/#host-headers-virtual-hosting">certain class of security vulnerability</a>.</p>

<p>In the square brackets, list the IP addresses or domain names associated with your Django server.  Each item should be listed in quotations with entries separated by a comma. Your list will also include <code>localhost</code>, since you will be proxying connections through a local Nginx instance. If you wish to include requests for an entire domain and any subdomains, prepend a period to the beginning of the entry. </p>

<p>In the snippet below, there are a few commented out examples that demonstrate what these entries should look like:</p>
<div class="code-label " title="~/django-polls/mysite/settings.py">~/django-polls/mysite/settings.py</div><pre class="code-pre "><code langs="">. . .
```
# The simplest case: just add the domain name(s) and IP addresses of your Django server
# ALLOWED_HOSTS = [ 'example.com', '203.0.113.5']
# To respond to 'example.com' and any subdomains, start the domain with a dot
# ALLOWED_HOSTS = ['.example.com', '203.0.113.5']
ALLOWED_HOSTS = ['<span class="highlight">your_server_domain_or_IP</span>', '<span class="highlight">second_domain_or_IP</span>', <span class="highlight">. . .</span>, 'localhost']
```
. . . 
</code></pre>
<p>Next, find the section of the file that configures database access.  It will start with <code>DATABASES</code>.  The configuration in the file is for a SQLite database.  We already created a PostgreSQL database for our project, so we need to adjust these settings.</p>

<p>We will tell Django to use the <code>psycopg2</code> database adaptor we installed with <code>pip</code>, instead of the default SQLite engine. We’ll also reuse the <strong>Connection Parameters</strong> referenced in <a href="https://www.digitalocean.com/community/tutorials/how-to-set-up-a-scalable-django-app-with-digitalocean-managed-databases-and-spaces#step-2-%E2%80%94-creating-the-postgresql-database-and-user">Step 2</a>. You can always find this information from the Managed Databases section of the DigitalOcean <a href="https://cloud.digitalocean.com/databases">Cloud Control Panel</a>.</p>

<p>Update the file with your database settings: the database name (<code>polls</code>), the database username, the database user’s password, and the database <code>host</code> and <code>port</code>. Be sure to replace the database-specific values with your own information:</p>
<div class="code-label " title="~/django-polls/mysite/settings.py">~/django-polls/mysite/settings.py</div><pre class="code-pre "><code langs="">. . .

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.<span class="highlight">postgresql_psycopg2</span>',
        'NAME': 'polls',
        'USER': '<span class="highlight">myprojectuser</span>',
        'PASSWORD': '<span class="highlight">password</span>',
        'HOST': '<span class="highlight">managed_db_host</span>',
        'PORT': '<span class="highlight">managed_db_port</span>',
    }
}

. . .
</code></pre>
<p>Next, move down to the bottom of the file and add a setting indicating where the static files should be placed. This is necessary so that Nginx can handle requests for these items. The following line tells Django to place them in a directory called <code>static</code> in the base project directory:</p>
<div class="code-label " title="~/django-polls/mysite/settings.py">~/django-polls/mysite/settings.py</div><pre class="code-pre "><code langs="">. . .

STATIC_URL = '/static/'
<span class="highlight">STATIC_ROOT = os.path.join(BASE_DIR, 'static/')</span>
</code></pre>
<p>Save and close the file when you are finished.</p>

<p>At this point, you’ve configured the Django project’s database, security, and static files settings. If you followed the <code>polls</code> tutorial from the start and did not clone the GitHub repo, you can move on to <a href="https://www.digitalocean.com/community/tutorials/how-to-set-up-a-scalable-django-app-with-digitalocean-managed-databases-and-spaces#step-6-%E2%80%94-testing-the-app">Step 6</a>. If you cloned the GitHub repo, there remains one additional step.</p>

<p>The Django settings file contains a <code>SECRET_KEY</code> variable that is used to create hashes for various Django objects. It’s important that it is set to a unique, unpredictable value. The <code>SECRET_KEY</code> variable has been scrubbed from the GitHub repository, so we’ll create a new one using a function built-in to the <code>django</code> Python package called <code>get_random_secret_key()</code>. From the command line, open up a Python interpreter:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">python
</li></ul></code></pre>
<p>You should see the following output and prompt:</p>
<pre class="code-pre "><code langs=""><div class="secondary-code-label " title="Output">Output</div>Python 3.6.7 (default, Oct 22 2018, 11:32:17)
[GCC 8.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
&gt;&gt;&gt;
</code></pre>
<p>Import the <code>get_random_secret_key</code> function from the Django package, then call the function:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix=">>>">from django.core.management.utils import get_random_secret_key
</li><li class="line" prefix=">>>">get_random_secret_key()
</li></ul></code></pre>
<p>Copy the resulting key to your clipboard.</p>

<p>Exit the Python interpreter by pressing <code>CTRL+D</code>.</p>

<p>Next, open up the settings file in your text editor once again:</p>
<pre class="code-pre "><code langs="">nano ~/django-polls/mysite/settings.py
</code></pre>
<p>Locate the <code>SECRET_KEY</code> variable and paste in the key you just generated:</p>
<div class="code-label " title="~/django-polls/mysite/settings.py">~/django-polls/mysite/settings.py</div><pre class="code-pre "><code langs="">. . .
```
# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = '<span class="highlight">your_secret_key_here</span>'
```
. . .
</code></pre>
<p>Save and close the file.</p>

<p>We’ll now test the app locally using the Django development server to ensure that everything’s been correctly configured.</p>

<div name="step-6-—-testing-the-app" data-unique="step-6-—-testing-the-app"></div><h2 id="step-6-—-testing-the-app">Step 6 — Testing the App</h2>

<p>Before we run the Django development server, we need to use the <code>manage.py</code> utility to create the database schema and collect static files into the <code>STATIC_ROOT</code> directory.</p>

<p>Navigate into the project’s base directory, and create the initial database schema in our PostgreSQL database using the <code>makemigrations</code> and <code>migrate</code> commands:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">cd django-polls
</li><li class="line" prefix="(polls) $">./manage.py makemigrations
</li><li class="line" prefix="(polls) $">./manage.py migrate
</li></ul></code></pre>
<p><code>makemigrations</code> will create the migrations, or database schema changes, based on the changes made to Django models. <code>migrate</code> will apply these migrations to the database schema. To learn more about migrations in Django, consult <a href="https://docs.djangoproject.com/en/2.1/topics/migrations/">Migrations</a> from the official Django documentation.</p>

<p>Create an administrative user for the project by typing:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">./manage.py createsuperuser
</li></ul></code></pre>
<p>You will have to select a username, provide an email address, and choose and confirm a password.</p>

<p>We can collect all of the static content into the directory location we configured by typing:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">./manage.py collectstatic
</li></ul></code></pre>
<p>The static files will then be placed in a directory called <code>static</code> within your project directory.</p>

<p>If you followed the initial server setup guide, you should have a UFW firewall protecting your server. In order to test the development server, we’ll have to allow access to the port we’ll be using.</p>

<p>Create an exception for port <code>8000</code> by typing:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">sudo ufw allow 8000
</li></ul></code></pre>
<h3 id="testing-the-app-using-the-django-development-server">Testing the App Using the Django Development Server</h3>

<p>Finally, you can test your project by starting the Django development server with this command:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">./manage.py runserver 0.0.0.0:8000
</li></ul></code></pre>
<p>In your web browser, visit your server’s domain name or IP address followed by <code>:8000</code> and the <code>polls</code> path:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">http://<span class="highlight">server_domain_or_IP</span>:8000/polls
</li></ul></code></pre>
<p>You should see the Polls app interface:</p>

<p><img src="https://assets.digitalocean.com/articles/scalable_django/polls_app.png" alt="Polls App Interface"></p>

<p>To check out the admin interface, visit your server’s domain name or IP address followed by <code>:8000</code> and the administrative interface’s path:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">http://<span class="highlight">server_domain_or_IP</span>:8000/admin
</li></ul></code></pre>
<p>You should see the Polls app admin authentication window:</p>

<p><img src="https://assets.digitalocean.com/articles/scalable_django/polls_admin.png" alt="Polls Admin Auth Page"></p>

<p>Enter the administrative username and password you created with the <code>createsuperuser</code> command.</p>

<p>After authenticating, you can access the Polls app’s administrative interface:</p>

<p class="growable"><img src="https://assets.digitalocean.com/articles/scalable_django/polls_admin_main.png" alt="Polls Admin Main Interface"></p>

<p>When you are finished exploring, hit <code>CTRL-C</code> in the terminal window to shut down the development server.</p>

<h3 id="testing-the-app-using-gunicorn">Testing the App Using Gunicorn</h3>

<p>The last thing we want to do before offloading static files is test Gunicorn to make sure that it can serve the application.  We can do this by entering our project directory and using <code>gunicorn</code> to load the project’s WSGI module:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">gunicorn --bind 0.0.0.0:8000 mysite.wsgi
</li></ul></code></pre>
<p>This will start Gunicorn on the same interface that the Django development server was running on. You can go back and test the app again.</p>

<p><span class="note"><strong>Note:</strong> The admin interface will not have any of the styling applied since Gunicorn does not know how to find the static CSS content responsible for this.<br></span></p>

<p>We passed Gunicorn a module by specifying the relative directory path to Django’s <code>wsgi.py</code> file, the entry point to our application,.  This file defines a function called <code>application</code>, which communicates with the application.  To learn more about the WSGI specification, click <a href="https://www.digitalocean.com/community/tutorials/how-to-set-up-uwsgi-and-nginx-to-serve-python-apps-on-ubuntu-14-04#definitions-and-concepts">here</a>.</p>

<p>When you are finished testing, hit <code>CTRL-C</code> in the terminal window to stop Gunicorn.</p>

<p>We’ll now offload the application’s static files to DigitalOcean Spaces.</p>

<div name="step-7-—-offloading-static-files-to-digitalocean-spaces" data-unique="step-7-—-offloading-static-files-to-digitalocean-spaces"></div><h2 id="step-7-—-offloading-static-files-to-digitalocean-spaces">Step 7 — Offloading Static Files to DigitalOcean Spaces</h2>

<p>At this point, Gunicorn can serve our Django application but not its static files. Usually we’d configure Nginx to serve these files, but in this tutorial we’ll offload them to DigitalOcean Spaces using the <a href="https://django-storages.readthedocs.io/en/latest/"><code>django-storages</code></a> plugin. This allows you to easily scale Django by centralizing its static content and freeing up server resources. In addition, you can deliver this static content using the DigitalOcean Spaces CDN. </p>

<p>For a full guide on offloading Django static files to Object storage, consult <a href="https://www.digitalocean.com/community/tutorials/how-to-set-up-object-storage-with-django">How to Set Up Object Storage with Django</a>.</p>

<h3 id="installing-and-configuring-django-storages">Installing and Configuring <code>django-storages</code></h3>

<p>We’ll begin by installing the <code>django-storages</code> Python package. The <code>django-storages</code> package provides Django with the <code>S3Boto3Storage</code> storage backend that uses the <code>boto3</code> library to upload files to any S3-compatible object storage service.</p>

<p>To start, install the<code>django-storages</code> and <code>boto3</code> Python packages using <code>pip</code>:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">pip install django-storages boto3
</li></ul></code></pre>
<p>Next, open your app’s Django settings file again:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">nano ~/django-polls/mysite/settings.py
</li></ul></code></pre>
<p>Navigate down to the <code>INSTALLED_APPS</code> section of the file, and append <code>storages</code> to the list of installed apps:</p>
<div class="code-label " title="~/django-polls/mysite/settings.py">~/django-polls/mysite/settings.py</div><pre class="code-pre "><code langs="">. . .

INSTALLED_APPS = [
    . . .
    'django.contrib.staticfiles',
    <span class="highlight">'storages',</span>
]

. . .
</code></pre>
<p>Scroll further down the file to the <code>STATIC_URL</code> we previously modified. We’ll now overwrite these values and append new <code>S3Boto3Storage</code> backend parameters. Delete the code you entered earlier, and add the following blocks, which include access and location information for your Space. Remember to replace the highlighted values here with your own information::</p>
<div class="code-label " title="~/django-polls/mysite/settings.py">~/django-polls/mysite/settings.py</div><pre class="code-pre "><code langs="">
. . .
```
# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/2.1/howto/static-files/

AWS_ACCESS_KEY_ID = <span class="highlight">'your_spaces_access_key'</span>
AWS_SECRET_ACCESS_KEY = <span class="highlight">'your_spaces_secret_key'</span>

AWS_STORAGE_BUCKET_NAME = <span class="highlight">'your_space_name'</span>
AWS_S3_ENDPOINT_URL = <span class="highlight">'spaces_endpoint_URL'</span>
AWS_S3_OBJECT_PARAMETERS = {
    'CacheControl': 'max-age=86400',
}
AWS_LOCATION = 'static'
AWS_DEFAULT_ACL = 'public-read'

STATICFILES_STORAGE = 'storages.backends.s3boto3.S3Boto3Storage'

STATIC_URL = '{}/{}/'.format(AWS_S3_ENDPOINT_URL, AWS_LOCATION)
STATIC_ROOT = 'static/'

</code></pre>
<p>We define the following configuration items:</p>

<ul>
<li><code>AWS_ACCESS_KEY_ID</code>: The Access Key ID for the Space, which you created in the tutorial prerequisites. If you didn’t create a set of Access Keys, consult <a href="https://www.digitalocean.com/docs/spaces/how-to/administrative-access/#access-keys">Sharing Access to Spaces with Access Keys</a>.</li>
<li><code>AWS_SECRET_ACCESS_KEY</code>: The secret key for the DigitalOcean Space.</li>
<li><code>AWS_STORAGE_BUCKET_NAME</code>: Your DigitalOcean Space name.</li>
<li><code>AWS_S3_ENDPOINT_URL</code> : The endpoint URL used to access the object storage service.  For DigitalOcean, this will be something like <code>https://nyc3.digitaloceanspaces.com</code> depending on the Space region.</li>
<li><code>AWS_S3_OBJECT_PARAMETERS</code> Sets the cache control headers on static files.</li>
<li><code>AWS_LOCATION</code>: Defines a directory within the object storage bucket where all static files will be placed.</li>
<li><code>AWS_DEFAULT_ACL</code>: Defines the access control list (ACL) for the static files. Setting it to <code>public-read</code> ensures that the files are publicly accessible to end users.</li>
<li><code>STATICFILES_STORAGE</code>: Sets the storage backend Django will use to offload static files. This backend should work with any S3-compatible backend, including DigitalOcean Spaces.</li>
<li><code>STATIC_URL</code>: Specifies the base URL that Django should use when generating URLs for static files.  Here, we combine the endpoint URL and the static files subdirectory to construct a base URL for static files. </li>
<li><code>STATIC_ROOT</code>: Specifies where to collect static files locally before copying them to object storage. </li>
</ul>

<p>Save and close the file when you’re done editing.</p>

<p>From now on, when you run <code>collectstatic</code>, Django will upload your app’s static files to the Space. When you start Django, it’ll begin serving static assets like CSS and Javascript from this Space.</p>

<p>In the next section, we’ll enable the CDN for this Space and optionally configure a custom subdomain for the Spaces CDN. This will speed up delivery of your Django project’s static files by caching them across a geographically-distributed network of edge servers. To learn more about CDNs, consult <a href="https://www.digitalocean.com/community/tutorials/using-a-cdn-to-speed-up-static-content-delivery">Using a CDN to Speed Up Static Content Delivery</a>. If you don’t want to enable Spaces CDN, skip ahead to <a href="https://www.digitalocean.com/community/tutorials/how-to-set-up-a-scalable-django-app-with-digitalocean-managed-databases-and-spaces#configuring-cors-headers">Configuring CORS Headers</a>.</p>

<h3 id="enabling-cdn-optional">Enabling CDN (Optional)</h3>

<p>To activate static file delivery via the DigitalOcean Spaces CDN, begin by enabling the CDN for your DigitalOcean Space. To learn how to do this, consult <a href="https://www.digitalocean.com/docs/spaces/how-to/enable-cdn/">How to Enable the Spaces CDN</a> from the DigitalOcean product documentation.</p>

<p>If you’d like to use a <a href="https://www.digitalocean.com/docs/spaces/how-to/customize-cdn-endpoint">custom domain</a> with Spaces CDN, create the subdomain CNAME record and appropriate SSL certificates by following <a href="https://www.digitalocean.com/docs/spaces/how-to/customize-cdn-endpoint">How to Customize the Spaces CDN Endpoint with a Subdomain</a>.</p>

<p>Using a custom domain with Spaces CDN is highly recommended. This will drastically improve Search Engine Optimization (SEO) for your site by keeping your offloaded asset URLs similar to your Django site’s URLs. To use a custom domain with Spaces CDN, you need to ensure that you first add your domain to your DigitalOcean account. To learn how to do this, consult <a href="https://www.digitalocean.com/docs/networking/dns/how-to/add-domains/">How to Add Domains</a>.</p>

<p>Once you’ve enabled the CDN for your Space and optionally created a custom subdomain for it, navigate to your Space using the <a href="https://cloud.digitalocean.com/spaces">Cloud Control Panel</a>. You should see a new <strong>Endpoints</strong> link under your Space name:</p>

<p class="growable"><img src="https://assets.digitalocean.com/articles/scalable_django/spaces_endpoints.png" alt="List of Space Endpoints"></p>

<p>These endpoints should contain your Space name. If you created a custom subdomain for Spaces CDN, this list will contain an additional endpoint called <strong>Subdomain</strong>.</p>

<p>The <strong>Edge</strong> endpoint routes requests for Spaces objects through the CDN, serving them from the edge cache as much as possible. Note down this <strong>Edge</strong> endpoint, as we’ll use it to configure the <code>django-storages</code> plugin. If you created a subdomain for Spaces CDN, the <strong>Subdomain</strong> endpoint is an alias for this <strong>Edge</strong> endpoint.</p>

<p>Next, edit your app’s Django settings file once again:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">nano ~/django-polls/mysite/settings.py
</li></ul></code></pre>
<p>Navigate down to the Static Files section we recently modified. Add the <code>AWS_S3_CUSTOM_DOMAIN</code> parameter to configure the <code>django-storages</code> plugin CDN endpoint and update the <code>STATIC_URL</code> parameter to use this new CDN endpoint:</p>
<div class="code-label " title="~/django-polls/mysite/settings.py">~/django-polls/mysite/settings.py</div><pre class="code-pre "><code langs="">
. . .
```
# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/2.1/howto/static-files/
```
# Moving static assets to DigitalOcean Spaces as per:
# https://www.digitalocean.com/community/tutorials/how-to-set-up-object-storage-with-django
AWS_ACCESS_KEY_ID = 'your_spaces_access_key'
AWS_SECRET_ACCESS_KEY = 'your_spaces_secret_key'

AWS_STORAGE_BUCKET_NAME = 'your_space_name'
AWS_S3_ENDPOINT_URL = 'spaces_endpoint_URL'
<span class="highlight">AWS_S3_CUSTOM_DOMAIN = 'spaces_edge_endpoint_URL'</span>
AWS_S3_OBJECT_PARAMETERS = {
    'CacheControl': 'max-age=86400',
}
AWS_LOCATION = 'static'
AWS_DEFAULT_ACL = 'public-read'

STATICFILES_STORAGE = 'storages.backends.s3boto3.S3Boto3Storage'

STATIC_URL = '{}/{}/'.format(<span class="highlight">AWS_S3_CUSTOM_DOMAIN</span>, AWS_LOCATION)
STATIC_ROOT = 'static/'
</code></pre>
<p>Here, replace the <code>spaces_edge_endpoint_URL</code> with the Edge endpoint you just noted down, truncating the <code>https://</code> prefix. For example, if the Edge endpoint URL is <code>https://<span class="highlight">example.sfo2</span>.cdn.digitaloceanspaces.com</code>, <code>AWS_S3_CUSTOM_DOMAIN</code> should be set to <code><span class="highlight">example.sfo2</span>.cdn.digitaloceanspaces.com</code>.</p>

<p>If you created a custom subdomain, replace <code>spaces_edge_endpoint_URL</code> with the custom subdomain endpoint, truncating the <code>https://</code> prefix. For example, if the subdomain endpoint URL is <code>https://<span class="highlight">assets</span>.example.com</code>, <code>AWS_S3_CUSTOM_DOMAIN</code> should be set to <code><span class="highlight">assets</span>.example.com</code>.</p>

<p>When you’re done, save and close the file.</p>

<p>When you start Django, it will now serve static content using the CDN for your DigitalOcean Space. </p>

<p>Before we test that this is all functioning correctly, we need to configure <a href="https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS">Cross-Origin Resource Sharing (CORS)</a> headers for our Spaces files or access to certain static assets may be denied by your web browser. If you are using a custom subdomain with Spaces CDN for the same domain used by Django, you can skip ahead to <a href="https://www.digitalocean.com/community/tutorials/how-to-set-up-a-scalable-django-app-with-digitalocean-managed-databases-and-spaces#testing-spaces-static-file-delivery">Testing Spaces Static File Delivery</a>.</p>

<h3 id="configuring-cors-headers">Configuring CORS Headers</h3>

<p>CORS headers tell the web browser that an application running at one domain can access scripts or resources located at another. In this case, we need to allow cross-origin resource sharing for our Django server’s domain so that requests for static files in the Space are not denied by the web browser. </p>

<p><span class="note"><strong>Note:</strong> This step is only necessary if you are <strong>not</strong> using a custom subdomain with Spaces CDN.<br></span></p>

<p>To begin, navigate to the <strong>Settings</strong> page of your Space using the Cloud Control Panel:</p>

<p class="growable"><img src="https://assets.nyc3.cdn.digitaloceanspaces.com/spaces/settings.png" alt="Screenshot of the Settings tab"></p>

<p>In the <strong>CORS Configurations</strong> section, click <strong>Add</strong>.</p>

<p class="growable"><img src="https://assets.nyc3.cdn.digitaloceanspaces.com/spaces/cors-options.png" alt="CORS advanced settings"></p>

<p>Here, under <strong>Origin</strong>, enter the wildcard origin,  <code>*</code> </p>

<p><span class="warning"><strong>Warning:</strong> When you deploy your app into production, be sure to change this value to your exact origin domain (including the <code>http://</code> or <code>https://</code> protocol). Leaving this as the wildcard origin is insecure, and we do this here only for testing purposes since setting the origin to <a href="http://example.com:8000">http://example.com:8000</a> (using a nonstandard port) is currently not supported.<br></span></p>

<p>Under <strong>Allowed Methods</strong>, select <strong>GET</strong>.</p>

<p>Click on <strong>Add Header</strong>, and in text box that appears, enter <code>Access-Control-Allow-Origin</code>.</p>

<p>Set <strong>Access Control Max Age</strong> to <code>600</code> so that the header we just created expires every 10 minutes.</p>

<p>Click <strong>Save Options</strong>.</p>

<p>From now on, objects in your Space will contain the appropriate <code>Access-Control-Allow-Origin</code> response headers, allowing modern secure web browsers to fetch these files across domains.</p>

<h3 id="testing-spaces-static-file-delivery">Testing Spaces Static File Delivery</h3>

<p>We’ll now test that Django is correctly serving static files from our DigitalOcean Space. </p>

<p>Navigate to your Django app directory:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">cd ~/django-polls
</li></ul></code></pre>
<p>From here, run <code>collectstatic</code> to collect and upload static files to your DigitalOcean Space:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">python manage.py collectstatic
</li></ul></code></pre>
<p>You should see the following output:</p>
<pre class="code-pre "><code langs=""><div class="secondary-code-label " title="Output">Output</div>You have requested to collect static files at the destination
location as specified in your settings.

This will overwrite existing files!
Are you sure you want to do this?

Type 'yes' to continue, or 'no' to cancel: 
</code></pre>
<p>Type <code>yes</code> and hit <code>ENTER</code> to confirm.</p>

<p>You should then see output like the following</p>
<pre class="code-pre "><code langs=""><div class="secondary-code-label " title="Output">Output</div>121 static files copied.
</code></pre>
<p>This confirms that Django successfully uploaded the <code>polls</code> app static files to your Space. You can navigate to your Space using the <a href="https://cloud.digitalocean.com/spaces">Cloud Control Panel</a>, and inspect the files in the <code>static</code> directory. </p>

<p>Next, we’ll verify that Django is rewriting the appropriate URLs. </p>

<p>Start the Gunicorn server:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">gunicorn --bind 0.0.0.0:8000 mysite.wsgi    
</li></ul></code></pre>
<p>In your web browser, visit your server’s domain name or IP address followed by <code>:8000</code> and <code>/admin</code>:</p>
<pre class="code-pre "><code langs="">http://<span class="highlight">server_domain_or_IP</span>:8000/admin
</code></pre>
<p>You should once again see the Polls app admin authentication window, this time with correct styling.</p>

<p>Now, use your browser’s developer tools to inspect the page contents and reveal the source file storage locations.</p>

<p>To do this using Google Chrome, right-click the page, and select <strong>Inspect</strong>.</p>

<p>You should see the following window:</p>

<p class="growable"><img src="https://assets.digitalocean.com/articles/scalable_django/chrome_dev_tools.png" alt="Chrome Dev Tools Window"></p>

<p>From here, click on <strong>Sources</strong> in the toolbar. In the list of source files in the left-hand pane, you should see <code>/admin/login</code> under your Django server’s domain, and <code>static/admin</code> under your Space’s CDN endpoint. Within <code>static/admin</code>, you should see both the <code>css</code> and <code>fonts</code> directories.</p>

<p>This confirms that CSS stylesheets and fonts are correctly being served from your Space’s CDN.</p>

<p>When you are finished testing, hit <code>CTRL-C</code> in the terminal window to stop Gunicorn.</p>

<p>You can disable your active Python virtual environment by entering <code>deactivate</code>:</p>
<pre class="code-pre custom_prefix"><code langs=""><ul class="prefixed"><li class="line" prefix="(polls) $">deactivate
</li></ul></code></pre>
<p>Your prompt should return to normal.</p>

<p>At this point you’ve successfully offloaded static files from your Django server, and are serving them from object storage. We can now move on to configuring Gunicorn to start automatically as a system service.</p>

<div name="step-8-—-creating-systemd-socket-and-service-files-for-gunicorn" data-unique="step-8-—-creating-systemd-socket-and-service-files-for-gunicorn"></div><h2 id="step-8-—-creating-systemd-socket-and-service-files-for-gunicorn">Step 8 — Creating systemd Socket and Service Files for Gunicorn</h2>

<p>In <a href="https://www.digitalocean.com/community/tutorials/how-to-set-up-a-scalable-django-app-with-digitalocean-managed-databases-and-spaces#step-6-%E2%80%94-testing-the-app">Step 6</a> we tested that Gunicorn can interact with our Django application, but we should implement a more robust way of starting and stopping the application server. To accomplish this, we’ll make systemd service and socket files.</p>

<p>The Gunicorn socket will be created at boot and will listen for connections.  When a connection occurs, systemd will automatically start the Gunicorn process to handle the connection.</p>

<p>Start by creating and opening a systemd socket file for Gunicorn with <code>sudo</code> privileges:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo nano /etc/systemd/system/gunicorn.socket
</li></ul></code></pre>
<p>Inside, we will create a <code>[Unit]</code> section to describe the socket, a <code>[Socket]</code> section to define the socket location, and an <code>[Install]</code> section to make sure the socket is created at the right time. Add the following code to the file:</p>
<div class="code-label " title="/etc/systemd/system/gunicorn.socket">/etc/systemd/system/gunicorn.socket</div><pre class="code-pre "><code langs="">[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock

[Install]
WantedBy=sockets.target
</code></pre>
<p>Save and close the file when you are finished.</p>

<p>Next, create and open a systemd service file for Gunicorn with <code>sudo</code> privileges in your text editor.  The service filename should match the socket filename with the exception of the extension:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo nano /etc/systemd/system/gunicorn.service
</li></ul></code></pre>
<p>Start with the <code>[Unit]</code> section, which specifies metadata and dependencies.  We’ll put a description of our service here and tell the init system to only start this after the networking target has been reached.  Because our service relies on the socket from the socket file, we need to include a <code>Requires</code> directive to indicate that relationship:</p>
<div class="code-label " title="/etc/systemd/system/gunicorn.service">/etc/systemd/system/gunicorn.service</div><pre class="code-pre "><code langs="">[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target
</code></pre>
<p>Next, we’ll open up the <code>[Service]</code> section. We’ll specify the user and group that we want to process to run under. We will give our regular user account ownership of the process since it owns all of the relevant files. We’ll give group ownership to the <code>www-data</code> group so that Nginx can communicate easily with Gunicorn.</p>

<p>We’ll then map out the working directory and specify the command to use to start the service.  In this case, we’ll have to specify the full path to the Gunicorn executable, which is installed within our virtual environment.  We will bind the process to the Unix socket we created within the <code>/run</code> directory so that the process can communicate with Nginx.  We log all data to standard output so that the <code>journald</code> process can collect the Gunicorn logs. We can also specify any optional Gunicorn tweaks here, like the number of worker processes. Here, we run Gunicorn with 3 worker processes.</p>

<p>Add the following Service section to the file. Be sure to replace the username listed here with your own username: </p>
<div class="code-label " title="/etc/systemd/system/gunicorn.service">/etc/systemd/system/gunicorn.service</div><pre class="code-pre "><code langs="">[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
User=<span class="highlight">sammy</span>
Group=www-data
WorkingDirectory=/home/<span class="highlight">sammy</span>/django-polls
ExecStart=/home/<span class="highlight">sammy</span>/envs/polls/bin/gunicorn \
          --access-logfile - \
          --workers 3 \
          --bind unix:/run/gunicorn.sock \
          mysite.wsgi:application
</code></pre>
<p>Finally, we’ll add an <code>[Install]</code> section. This will tell systemd what to link this service to if we enable it to start at boot. We want this service to start when the regular multi-user system is up and running:</p>
<div class="code-label " title="/etc/systemd/system/gunicorn.service">/etc/systemd/system/gunicorn.service</div><pre class="code-pre "><code langs="">[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
User=<span class="highlight">sammy</span>
Group=www-data
WorkingDirectory=/home/<span class="highlight">sammy</span>/django-polls
ExecStart=/home/<span class="highlight">sammy</span>/envs/polls/bin/gunicorn \
          --access-logfile - \
          --workers 3 \
          --bind unix:/run/gunicorn.sock \
          mysite.wsgi:application

[Install]
WantedBy=multi-user.target
</code></pre>
<p>With that, our systemd service file is complete. Save and close it now.</p>

<p>We can now start and enable the Gunicorn socket.  This will create the socket file at <code>/run/gunicorn.sock</code> now and at boot.  When a connection is made to that socket, systemd will automatically start the <code>gunicorn.service</code> to handle it:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo systemctl start gunicorn.socket
</li><li class="line" prefix="$">sudo systemctl enable gunicorn.socket
</li></ul></code></pre>
<p>We can confirm that the operation was successful by checking for the socket file.</p>

<h3 id="checking-for-the-gunicorn-socket-file">Checking for the Gunicorn Socket File</h3>

<p>Check the status of the process to find out whether it started successfully:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo systemctl status gunicorn.socket
</li></ul></code></pre>
<p>You should see the following output:</p>
<pre class="code-pre "><code langs=""><div class="secondary-code-label " title="Output">Output</div>Failed to dump process list, ignoring: No such file or directory
● gunicorn.socket - gunicorn socket
   Loaded: loaded (/etc/systemd/system/gunicorn.socket; enabled; vendor preset: enabled)
   Active: active (running) since Tue 2019-03-05 19:19:16 UTC; 1h 22min ago
   Listen: /run/gunicorn.sock (Stream)
   CGroup: /system.slice/gunicorn.socket

Mar 05 19:19:16 django systemd[1]: Listening on gunicorn socket.
</code></pre>
<p>Next, check for the existence of the <code>gunicorn.sock</code> file within the <code>/run</code> directory:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">file /run/gunicorn.sock
</li></ul></code></pre><pre class="code-pre "><code langs=""><div class="secondary-code-label " title="Output">Output</div>/run/gunicorn.sock: socket
</code></pre>
<p>If the <code>systemctl status</code> command indicated that an error occurred, or if you do not find the <code>gunicorn.sock</code> file in the directory, it’s an indication that the Gunicorn socket was not created correctly.  Check the Gunicorn socket’s logs by typing:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo journalctl -u gunicorn.socket
</li></ul></code></pre>
<p>Take another look at your <code>/etc/systemd/system/gunicorn.socket</code> file to fix any problems before continuing.</p>

<h3 id="testing-socket-activation">Testing Socket Activation</h3>

<p>Currently, if you’ve only started the <code>gunicorn.socket</code> unit, the <code>gunicorn.service</code> will not be active, since the socket has not yet received any connections.  You can check this by typing:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo systemctl status gunicorn
</li></ul></code></pre><pre class="code-pre "><code langs=""><div class="secondary-code-label " title="Output">Output</div>● gunicorn.service - gunicorn daemon
   Loaded: loaded (/etc/systemd/system/gunicorn.service; disabled; vendor preset: enabled)
   <span class="highlight">Active: inactive (dead)</span>
</code></pre>
<p>To test the socket activation mechanism, we can send a connection to the socket through <code>curl</code> by typing:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">curl --unix-socket /run/gunicorn.sock localhost
</li></ul></code></pre>
<p>You should see the HTML output from your application in the terminal.  This indicates that Gunicorn has started and is able to serve your Django application.  You can verify that the Gunicorn service is running by typing:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo systemctl status gunicorn
</li></ul></code></pre><pre class="code-pre "><code langs=""><div class="secondary-code-label " title="Output">Output</div>● gunicorn.service - gunicorn daemon
   Loaded: loaded (/etc/systemd/system/gunicorn.service; disabled; vendor preset: enabled)
   Active: active (running) since Tue 2019-03-05 20:43:56 UTC; 1s ago
 Main PID: 19074 (gunicorn)
    Tasks: 4 (limit: 4915)
   CGroup: /system.slice/gunicorn.service
           ├─19074 /home/sammy/envs/polls/bin/python3 /home/sammy/envs/polls/bin/gunicorn --access-logfile - --workers 3 --bind unix:/run/gunicorn.sock mysite.wsgi:application
           ├─19098 /home/sammy/envs/polls/bin/python3 /home/sammy/envs/polls/bin/gunicorn 
. . .

Mar 05 20:43:56 django systemd[1]: Started gunicorn daemon.
Mar 05 20:43:56 django gunicorn[19074]: [2019-03-05 20:43:56 +0000] [19074] [INFO] Starting gunicorn 19.9.0
. . .
Mar 05 20:44:15 django gunicorn[19074]:  - - [05/Mar/2019:20:44:15 +0000] "GET / HTTP/1.1" 301 0 "-" "curl/7.58.0"
</code></pre>
<p>If the output from <code>curl</code> or the output of <code>systemctl status</code> indicates that a problem occurred, check the logs for additional details:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo journalctl -u gunicorn
</li></ul></code></pre>
<p>You can also check your <code>/etc/systemd/system/gunicorn.service</code> file for problems.  If you make changes to this file, be sure to reload the daemon to reread the service definition and restart the Gunicorn process:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo systemctl daemon-reload
</li><li class="line" prefix="$">sudo systemctl restart gunicorn
</li></ul></code></pre>
<p>Make sure you troubleshoot any issues before continuing on to configuring the Nginx server.</p>

<div name="step-8-—-configuring-nginx-https-and-gunicorn-proxy-passing" data-unique="step-8-—-configuring-nginx-https-and-gunicorn-proxy-passing"></div><h2 id="step-8-—-configuring-nginx-https-and-gunicorn-proxy-passing">Step 8 — Configuring Nginx HTTPS and Gunicorn Proxy Passing</h2>

<p>Now that Gunicorn is set up in a more robust fashion, we need to configure Nginx to encrypt connections and hand off traffic to the Gunicorn process.</p>

<p>If you followed the preqrequisites and set up Nginx with Let’s Encrypt, you should already have a server block file corresponding to your domain available to you in Nginx’s <code>sites-available</code> directory. If not, follow <a href="https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04">How To Secure Nginx with Let’s Encrypt on Ubuntu 18.04</a> and return to this step. </p>

<p>Before we edit this <code><span class="highlight">example.com</span></code> server block file, we’ll first remove the <code>default</code> server block file that gets rolled out by default after installing Nginx:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo rm /etc/nginx/sites-enabled/default
</li></ul></code></pre>
<p>We’ll now modify the <code><span class="highlight">example.com</span></code> server block file to pass traffic to Gunicorn instead of the default <code>index.html</code> page configured in the prerequisite step.</p>

<p>Open the server block file corresponding to your domain in your editor:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo nano /etc/nginx/sites-available/<span class="highlight">example.com</span>
</li></ul></code></pre>
<p>You should see something like the following:</p>
<div class="code-label " title="/etc/nginx/sites-available/example.com">/etc/nginx/sites-available/example.com</div><pre class="code-pre "><code langs="">server {

        root /var/www/<span class="highlight">example.com</span>/html;
        index index.html index.htm index.nginx-debian.html;

        server_name <span class="highlight">example.com www.example.com</span>;

        location / {
                try_files $uri $uri/ =404;
        }

    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/<span class="highlight">example.com</span>/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/<span class="highlight">example.com</span>/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}

server {
    if ($host = <span class="highlight">example.com</span>) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


        listen 80;
        listen [::]:80;

        server_name <span class="highlight">example.com www.example.com</span>;
    return 404; # managed by Certbot


}
</code></pre>
<p>This is a combination of the default server block file created in <a href="https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04#step-5-setting-up-server-blocks-(recommended)">How to Install Nginx on Ubuntu 18.04</a> as well as additions appended automatically by Let’s Encrypt. We are going to delete the contents of this file and write a new configuration that redirects HTTP traffic to HTTPS, and forwards incoming requests to the Gunicorn socket we created in the previous step.</p>

<p>If you’d like, you can make a backup of this file using <code>cp</code>. Quit your text editor and create a backup called <code>example.com.old</code>:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo cp /etc/nginx/sites-available/<span class="highlight">example.com</span> /etc/nginx/sites-available/<span class="highlight">example.com</span>.old
</li></ul></code></pre>
<p>Now, reopen the file and delete its contents. We’ll build the new configuration block by block. </p>

<p>Begin by pasting in the following block, which redirects HTTP requests at port <code>80</code> to HTTPS:</p>
<div class="code-label " title="/etc/nginx/sites-available/example.com">/etc/nginx/sites-available/example.com</div><pre class="code-pre "><code langs="">server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    return 301 https://<span class="highlight">example.com</span>$request_uri;
}
</code></pre>
<p>Here we listen for HTTP IPv4 and IPv6 requests on port <code>80</code> and send a 301 response header to redirect the request to HTTPS port <code>443</code> using the <code><span class="highlight">example.com</span></code> domain. This will also redirect direct HTTP requests to the server’s IP address. </p>

<p>After this block, append the following block of config code that handles HTTPS requests for the <code>example.com</code> domain:</p>
<div class="code-label " title="/etc/nginx/sites-available/example.com">/etc/nginx/sites-available/example.com</div><pre class="code-pre "><code langs="">. . . 
server {
    listen [::]:443 ssl ipv6only=on;
    listen 443 ssl;
    server_name <span class="highlight">example.com www.example.com</span>;

    # Let's Encrypt parameters
    ssl_certificate /etc/letsencrypt/live/<span class="highlight">example.com</span>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<span class="highlight">example.com</span>/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location = /favicon.ico { access_log off; log_not_found off; }

    location / {
        proxy_pass         http://unix:/run/gunicorn.sock;
        proxy_redirect     off;

        proxy_set_header   Host              $http_host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto https;
    }
}
</code></pre>
<p>Here, we first listen on port <code>443</code> for requests hitting the <code><span class="highlight">example.com</span></code> and <code>www.<span class="highlight">example.com</span></code> domains. </p>

<p>Next, we provide the same Let’s Encrypt configuration included in the default server block file, which specifies the location of the SSL certificate and private key, as well as some additional security parameters.</p>

<p>The <code>location = /favicon.ico</code> line instructs Nginx to ignore any problems with finding a favicon.</p>

<p>The last <code>location = /</code> block instructs Nginx to hand off requests to the Gunicorn socket configured in <a href="https://www.digitalocean.com/community/tutorials/how-to-set-up-a-scalable-django-app-with-digitalocean-managed-databases-and-spaces#step-8-%E2%80%94-creating-systemd-socket-and-service-files-for-gunicorn">Step 8</a>. In addition, it adds headers to inform the upstream Django server that a request has been forwarded and to provide it with various request properties.</p>

<p>After you’ve pasted in those two configuration blocks, the final file should look something like this:</p>
<div class="code-label " title="/etc/nginx/sites-available/example.com">/etc/nginx/sites-available/example.com</div><pre class="code-pre "><code langs="">server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    return 301 https://<span class="highlight">example.com</span>$request_uri;
}
server {
        listen [::]:443 ssl ipv6only=on;
        listen 443 ssl;
        server_name <span class="highlight">example.com www.example.com</span>;

        # Let's Encrypt parameters
        ssl_certificate /etc/letsencrypt/live/<span class="highlight">example.com</span>/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/<span class="highlight">example.com</span>/privkey.pem;
        include /etc/letsencrypt/options-ssl-nginx.conf;
        ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

        location = /favicon.ico { access_log off; log_not_found off; }

        location / {
          proxy_pass         http://unix:/run/gunicorn.sock;
          proxy_redirect     off;

          proxy_set_header   Host              $http_host;
          proxy_set_header   X-Real-IP         $remote_addr;
          proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
          proxy_set_header   X-Forwarded-Proto https;
        }
}
</code></pre>
<p>Save and close the file when you are finished.</p>

<p>Test your Nginx configuration for syntax errors by typing:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo nginx -t
</li></ul></code></pre>
<p>If your configuration is error-free, restart Nginx by typing:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo systemctl restart nginx
</li></ul></code></pre>
<p>You should now be able to visit your server’s domain or IP address to view your application. Your browser should be using a secure HTTPS connection to connect to the Django backend. </p>

<p>To completely secure our Django project, we need to add a couple of security parameters to its <code>settings.py</code> file. Reopen this file in your editor:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">nano ~/django-polls/mysite/settings.py
</li></ul></code></pre>
<p>Scroll to the bottom of the file, and add the following parameters:</p>
<div class="code-label " title="~/django-polls/mysite/settings.py">~/django-polls/mysite/settings.py</div><pre class="code-pre "><code langs="">. . .

SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_SSL_REDIRECT = True
</code></pre>
<p>These settings tell Django that you have enabled HTTPS on your server, and instruct it to use “secure” cookies. To learn more about these settings, consult the <a href="https://docs.djangoproject.com/en/2.1/topics/security/#ssl-https">SSL/HTTPS section</a> of <a href="https://docs.djangoproject.com/en/2.1/topics/security/#security-in-django">Security in Django</a>.</p>

<p>When you’re done, save and close the file.</p>

<p>Finally, restart Gunicorn:</p>
<pre class="code-pre command"><code langs=""><ul class="prefixed"><li class="line" prefix="$">sudo systemctl restart gunicorn
</li></ul></code></pre>
<p>At this point, you have configured Nginx to redirect HTTP requests and hand off these requests to Gunicorn. HTTPS should now be fully enabled for your Django project and app. If you’re running into errors, this discussion on <a href="https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-18-04#troubleshooting-nginx-and-gunicorn">troubleshooting Nginx and Gunicorn</a> may help. </p>

<p><span class="warning"><strong>Warning:</strong> If you did <strong>not</strong> configure a custom subdomain for Spaces CDN, as stated in <a href="https://www.digitalocean.com/community/tutorials/how-to-set-up-a-scalable-django-app-with-digitalocean-managed-databases-and-spaces#configuring-cors-headers"><strong>Configuring CORS Headers</strong></a>, be sure to change the <strong>Origin</strong> from the wildcard <code>*</code> domain to your domain name (<code>https://example.com</code> in this guide) before making your app accessible to end users.<br></span></p>

<div name="conclusion" data-unique="conclusion"></div><h2 id="conclusion">Conclusion</h2>

<p>In this guide, you set up and configured  a scalable Django application running on an Ubuntu 18.04 server. This setup can be replicated across multiple servers to create a highly-available architecture. Furthermore, this app and its config can be containerized using <a href="http://nginx.org/en/docs/http/configuring_https_servers.html">Docker</a> or another container runtime to ease deployment and scaling. These containers can then be deployed into a container cluster like <a href="https://kubernetes.io/">Kubernetes</a>. In an upcoming Tutorial series, we will explore how to containerize and modernize this Django <code>polls</code> app so that it can run in a Kubernetes cluster.</p>

<p>In addition to static files, you may also wish to offload your Django Media files to object storage. To learn how to do this, consult <a href="https://www.caktusgroup.com/blog/2014/11/10/Using-Amazon-S3-to-store-your-Django-sites-static-and-media-files/">Using Amazon S3 to Store your Django Site’s Static and Media Files</a>. You might also consider compressing static files to further optimize their delivery to end users. To do this, you can use a Django plugin like <a href="https://github.com/django-compressor/django-compressor">Django compressor</a>.</p>

    </div>