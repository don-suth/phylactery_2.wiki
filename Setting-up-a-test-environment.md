This guide will attempt to give you access to everything you need to develop and test your own changes to phylactery.

This is attempting to cover Linux / Mac installations, and assumes basic command line knowledge. If you wish to use windows, you're on your own.

### Step 1: Install Python and Git

Check if you have them already before installing them again. In the command line, you can use `python --version` or `python3 --version` to check your python version, and `git --version` to check for git.

You'll want Python 3.11 or higher.

If you don't have them, install as per your operating system instructions. 

### Step 2: Fork the repository.

In order for you to commit the changes you make, you're going to need your own copy of the repo for you to mess with. This is done by "forking" it.

Go to the [main repo page](https://github.com/don-suth/phylactery_2) and click the "fork" button to make your own copy. Take note of the URL of your new repo.

### Step 3: Clone your copy of the repository

In the command line, navigate to a directory where you want to store the code.

Run `git clone <your repo url>.git`, which should download all the code in the repo.

### Install PostgreSQL

You'll need a database with which for phylactery to run. PostgreSQL is that. Note that phylactery makes use of some PostgreSQL exclusive features, so only PostgreSQL is supported.

<more instructions>

<create a DB with the right username and password>

### Install Redis

Redis is a fast key/value storage system, which is used by phylactery to talk to the other parts of the app (including the Discord bot and the task system). It's not strictly necessary, but strange things could happen if it isn't running.

<more instructions>

### Create a python virtual environment



### Install requirements

<todo>

### Configuration

#### Create a .env file

Create a .env file, and put something in it for `DISCORD_SECRET`.

#### Creating a superuser

- `python manage.py createsuperuser`
- Log in to the admin and manually add a Membership, Webkeeper role, and Superuser role.
- Re-kick the "sync permissions"
- ????
- Done?

Maybe make a command to do this as well?

#### Initialise some redis keys

- Door status
- Door timestamp
- Door gatekeeper

