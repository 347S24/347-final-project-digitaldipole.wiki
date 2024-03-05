# \~Wiki\~  

## Setup
### Prerequisites:
- ~`miniconda3` (should have from _Wedge of Django_)~
- Python 3.11.8
- `pipx`
- `npx` (likely do not have from _Wedge_)
- `npm` (likely do not have from _Wedge_)

## _Aside:_ Git & Git best practices:
- **work on features in separate branches**
    - from the command line: `git checkout -b <branch name>`
    - Once you are satisfied with your branch and wish to push some changes:
        - `git add .`
        - `git commit -m "<summary of changes, etc.>"`
        - `git checkout main`
        - `git merge <branch name>`
        - `git push`

### Getting started
1. Clone the repository into a folder on your machine
1. Setup the venv
   - open the *parent* directory of the repo you just cloned
   - Run `python -m venv chemenv`
   - `cd` back into the repository folder (`digitaldipole/`) and run `source ../chemenv/bin/activate
   - Your command line prompt should now be prefixed with `(chemenv)`
1. The django project is already setup, so you do not need to run `django-admin startproject <proj>`
1. Run `pre-commit install` just in case.

## Quotidian Preliminaries
1. Activate the venv before testing
    - 