# Management Commands
Django allows management commands to be run using the command below replacing \_command\_ with the actual command.

`python manage.py _command_`

The django documentation for this can be found [here](https://docs.djangoproject.com/en/5.1/howto/custom-management-commands/).

# Server Quick Start Guide

As a quick reference on how to get the server running:

1. Start a terminal and run the following commands:

`pipenv shell`

`python manage.py makemigrations`

`python manage.py migrate`

`python manage.py runserver`

2. Start another terminal and run the command:

`npm run dev`

3. Finally start a third terminal, this is the terminal you'll use to run commands, run the command:

`pipenv shell`

# Making New Commands

To add a command it needs to be added to in claytontv\catalogue\management\commands folder. (the management and commands folder need __init__ files, these have already been added to the folder structure, these do not need to contain anything.

The command will be the name of the file e.g. importer is the name of the file i.e. importer.py. It is not referenced in the file itself.

To make a command it needs to contain a class called command that inherits from the Django "BaseCommand" class.

`class Command(BaseCommand):`

The class then requires two functions for the command to funciton:

`def add_arguments(self, parser):`

and

`def handle(self, *args, **options):`

The first of these is how you define the arguments and commands for your code, the second is where the code that is executed when the command is run actually resides.

# Current Commands

##importer
###Function
Imports the bible book data table from a CSV
###Options
--DEBUG : This runs the command verbosely for debug purposes.


Run the current commands with: `python manage.py <command_name>`

For example, for the legacy db import, have the relevant csv files in the CSV folder and the link table in the catalogue/management/commands folder. 
The run `python manage.py import_all`
