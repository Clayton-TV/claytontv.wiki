### Requirements

To generate follow the instructions to install it from:

https://github.com/Brobin/django-seed


### Generating randomised fake data

Then use the command in a terminal within the claytontv folder:

`$ python manage.py seed catalogue --number=15`

Where the number is the number of entries to create. 

### Troubleshooting

You may first need to install python_seed and django_seed, and if prompted, psycopg2 with pip

### Adding data manually (if you would like real video examples)

Launch the server (`npm run dev` in one terminal, `python manage.py runserver` in another) and go to the localhost page prompted from the python launch (e.g.  http://127.0.0.1:8000/ ). Click in the address bar in your browser and add 'admin' to the end of the localhost address ( http://127.0.0.1:8000/admin) this will take you to the django admin page. 

You can then enter your admin login details to access this page and it will show you the contents of your local database. You can manually add new entries to the database from this page. (For instructions on getting admin login details for this page please see the 'viewing the database' section of the Database wiki page.
