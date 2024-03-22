### Prerequisites
1. Python 3.11.8 
    - I'm using this version globally for now, you could use `asdf` or another version manager to specify which python to use for this project if you do not wish to use 3.11.8 globally
1. You may want to be in WSL, or in a linux distro if you've got one

## Getting it up and running

1. Clone the repository to your machine the usual way
    - there is a preconfigured environment, `chemenv` in the root, which you can activate with `source chemenv/bin/activate` if run from the root
1. `cd` to dipole/frontend, then:
    - run `npm install` 
    - run `npm run autobuild` to update the built files anytime you change frontend files.
1. Install even more requirements
    - `cd` back into the root
    - run `pip install -r requirements/local.txt`
1. you'll need to create the database
    - run `createdb dipole` to create the database
    - if you don't have peer authentication, i.e., postgres doesn't use your default OS credentials as user/pw, you likely need to manually specify the user & password
1. Do all the django-y things
    - run `./manage.py makemigrations`
    - then `./manage.py migrate`
1. Try running the backend
    - run `./manage.py runserver`

