## Prerequisites
* Python 3.11.8 (On Windows, use the correct installer for your machine [here](https://www.python.org/downloads/release/python-3118/)
    - During install from, **be sure to check the first 3 options before setup begins.**
    - For Mac folks, I'm using this version globally for now, you could use `asdf` or another version manager to specify which python to use for this project if you do not wish to use 3.11.8 globally
* [postgreSQL v16](https://www.postgresql.org/download/windows/)
* [pgadmin4](https://www.pgadmin.org/download/pgadmin-4-windows/)
* For Windows folks:
    - [Visual C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)


Windows pals: _Before continuing, ensure the right version of Python is set_: `where.exe python`
* if you see a version other than 3.11.8, you'll have to modify environment variables
   - Hit the windows key and search for "environment variables" 
   - In the _User Variables_ section, double click the _Path_ option
   - IF you don't need/use your other version of Python, edit it and paste in the path to your Python 3.11.8 executable
* once done, rerun `where.exe python` to ensure you've got 3.11.8


## Getting the environment up and running

1. Clone the repository to your machine
    * If your machine has an SSH key configured with github, you should be able to do so with: `git@github.com:347S24/347-final-project-digitaldipole.git`
    * Otherwise, you can do the VSCode GUI way w/ the HTTP option from the "Code" dropdown in the repository home

1. Once cloned, open in VSCode: `code <project directory>`

1. There is no longer a preconfigured environment, so you'll have to set it up manually:
    * `cd` into the project's parent directory
    * `python -m venv chemenv`

1. Activate the venv 
    * PSYCH - In order to activate the venv you'll probably need to modify your permissions: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned` 
    * Also the activation command is not the same as on linux/mac. If you've followed the above steps, and are in powershell in your project directory (not the parent), you should be running the `activate.ps1` script one level above in the venv's folder

1. Moment of truth
    * From the project directory, run `pip install -r requirements/local.txt`

## Making the database

1. With pgadmin4 and postgres installation done, you'll want to launch pgadmin
    * It may prompt you for a password that you may have made during installation
    * Make a new user/role, probably just call it `dipole` with password `dipolepassword`
    * Make a new database, call it dipole, and make the owner... dipole (really)
1. go back to VSCode or whichever editor has the project directory open.
    * open up `.env` and change the line in there to be: `DATABASE_URL=postgres://dipole:dipolepassword@localhost:5432/dipole`

## Frontend Setup
1. check that you have npm and node:
    - `where.exe npm`
    - `where.exe node`
1. from the project directory, `cd` into `dipole/frontend`
    - `npm install` 
    - `npm run autobuild`

## Actual moment of truth
1. Do all the django-y things
    - Change directory once more back to project directory
    - then `./manage.py migrate`
1. Try running the backend: `./manage.py runserver`