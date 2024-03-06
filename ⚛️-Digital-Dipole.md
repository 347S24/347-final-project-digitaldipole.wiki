# \~Wiki\~  

## Setup
### Prerequisites:
- ~`miniconda3` (should have from _Wedge of Django_)~
- Python 3.11.8
- [pgadmin4](https://www.pgadmin.org)
- `pipx`
- `npx`
- `npm`

## _Aside:_ Git & Git best practices:
- **work on features in separate branches**
    - from the command line: `git checkout -b <branch name>`
    - Once you are satisfied with your branch and wish to push some changes:
        - `git add .`
        - _**!IMPORTANT!**_ run `pre-commit` before committing. If there are any failures, just rerun `git add .`. Then you are fine to proceed.
        - `git commit -m "<summary of changes, etc.>"`
        - `git checkout main`
        - `git merge <branch name>`
        - `git push`

## Getting started
1. Clone the repository into a directory of your choosing
1. Activate the venv with: `source chemenv/bin/activate`
1. Add the following lines to your .bashrc file: <br>
`export DIPOLE_HOME="<absolute path to your local clone's directory>"` <br>
`export DJANGO_READ_DOT_ENV_FILE=True`
1. In pgadmin4, create a new role/login with name `DipoleDev`, give it a password you won't forget, and then grant it every possible permission
1. In your clone's folder, run: `createdb --username=DipoleDev digitaldipole`
### The big moment?
1. Run: <br>`python manage.py makemigrations`<br>`python manage.py migrate`
- If you have zero warnings/errors of any kind, things should be okay 🙇‍♂️
### The actual big moment
1. `python manage.py runserver` and `cmd`/`ctrl` click address of the dev server.
1. You should land on this page or something like it:
<img width="729" alt="initial_launch" src="https://github.com/347S24/347-final-project-digitaldipole/assets/137964366/e10b65c9-7889-43bb-ae08-c7846ccc3df8">


## Quotidian Preliminaries
1. launch your venv: <br>
`source chemenv/bin/activate`<br>
if that causes your shell to yell, check you're in the right directory
1. run the server: <br>
`python manage.py runserver`