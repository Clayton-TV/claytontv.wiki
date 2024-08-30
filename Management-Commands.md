# Management Commands
Django allows management commands to be run using the command below replacing \_command\_ with the actual command.

`python manage.py _command_`


# Making New Commands

To add a command it needs to be added to in claytontv\catalogue\management\commands folder. (the management and commands folder need __init__ files, these have already been added to the folder strucutre, these are empty.

The command will be the name of the file e.g. importer is the name of the file i.e. importer.py. It is not referenced in the file itself.

TBC....



# Current Commands

##importer
###Function
Imports the bible book data table from a CSV
###Options
--DEBUG : This runs the command verbosely for debug purposes.
