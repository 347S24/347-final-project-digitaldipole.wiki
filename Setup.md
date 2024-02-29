# Digital Dipole

## Setup
### Prerequisites:
- `miniconda3` (should have from _Wedge of Django_)
- `npx` (likely do not have from _Wedge_)
- `npm` (likely do not have from _Wedge_)

### Getting started
1. Clone the repository into a folder on your machine
2. _Aside:_ Git & Git best practice:
    - **work on features in separate branches**
    - from the command line: `git checkout -b <branch name>`
    - Once you are satisfied with your branch and wish to push some changes:
        - `git add .`
        - `git commit -m "<summary of changes, etc.>"`
        - `git checkout main`
        - `git merge <branch name>`
        - `git push`
3. Setup a conda virtual environment
    - `cd` into your clone's directory (or just open the folder in VSCode)
    - run `conda create -n <env name> python=3.8`
      (I called mine 'chemenv')
4. Activate the venv and install django (in this environment)
    - `conda activate <env name> && pip install django`
    - verify with `python -m django --version`
5. The django project is already setup, so you do not need to run `django-admin startproject <proj>`

More soon...