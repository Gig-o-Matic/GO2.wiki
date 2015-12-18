(These instructions may be a little OSX centric.)

1. Get and install git (used for source control) if you don't have it already.
In a terminal, cd to whatever parent dir you want, and then run
`    git clone https://github.com/SecondLiners/GO2.git`
this will put a GO2 directory under that parent folder.

2. Get the Anaconda distribution of Python from https://www.continuum.io/downloads - get Python version 2.7 (we will be using its package manager and in general don't trust the one built into Macs ;-) and install it. (After installation running 
`    which python`
should prove you are running the anaconda version.)

3. Download and install Google App Engine SDK for Python:
https://cloud.google.com/appengine/downloads#Google_App_Engine_SDK_for_Python

4. Once Google App Engine installed and running, hit plus at the bottom to create your local development instance of gig-o-matic. Enter "GO2" as the Application ID, and the Application Directory should be the parent directory (not the GO2 folder itself) Take note of the Port (where you'll connect to the app, 8080 by default) and the Admin Port (where you connect to app engine service, 8000 by default) and/or change the ports if you like.

5. One development task to run before testing out your local instance - gig-o-matic uses Babel to cover i18n translation etc, and you need to explicitly compile those messages at the start (and later, if you change/add to the message set). From a terminal, change to the GO2 directory and run
`    pybabel compile -f -d ./locale`
(???:do we need to install pybabel via conda ???)

6. Once that is done, you should be able to go to http://localhost:8080/ (or wherever) and see the login screen. Go ahead and create a user account for your main user (lets call that user Jane). 

7. Once you've created an account for Jane, we need to both set her as verified and as a superuser (so she can create bands) Go to the admin tools at http://localhost:8000/ and click Datastore Viewer. Select Entity Kind "Member" and then click "List Entities". Click the key for Jane, go down and set "is_superuser" to true and then "verified" to true, and click "Save Changes"

8. Log in as Jane and you should see an "Admin" selection in the top menu. Go to "Band Admin" and "Add a Band", edit the appropriate fields, and then hit Save. 
(???:whats clid--just some id? can it have spaces etc? ???)
Then go to Jane's profile and have her add herself to the new band, then go to the band's page using the link in the profile and accept the membership.

Some of the tools used:
* Python 2.7
* Google App Engine
* jinja2
* babel [[http://babel.pocoo.org/]]
* pytz
* python-dateutil

