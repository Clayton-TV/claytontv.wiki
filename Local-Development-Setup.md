# Getting set up for local development

In order to join in with local development, you will need to follow the README installation instructions (`git clone` the repository, and set up a virtual environment and install dependencies). As that process is documented elsewhere it won’t be repeated here. 

Assuming you have successfully cloned the repository and installed the dependencies, you then need to create a local database to connect to in order to view the website locally.

## Recommended Add Ons:
 - MySQL workbench (or similar DB viewer)
 - Docker

## Set up a local SQL server and database


### Step 1: Ensure Your Database Server is Running

MySQL Workbench is just a visual UI (a client); it doesn't actually run the database server itself. You need the background database engine running. 

Choose **Option A** if you want to install it directly on your machine, or **Option B** (highly recommended) if you want to spin it up instantly without installation headaches, though it does require Docker!

#### Option A: Install via Installer (Traditional)
* **Windows/Mac:** Download and run the **MySQL Community Server** installer from the official MySQL site. Make sure to set a `root` password you'll remember during setup.
* **Mac (via Homebrew):** Run `brew install mysql` then `brew services start mysql`.

#### Option B: Use Docker (The Modern, Frictionless Way)
If you have Docker installed, you don't need to install MySQL or Postgres on your machine at all. Just run one command in your terminal:

* **For MySQL:**
    ```bash
    docker run --name local-mysql -e MYSQL_ROOT_PASSWORD=mysecretpassword -p 3306:3306 -d mysql:latest
    ```


### Step 2: Create a Blank Database

Now that the server is running, you need to create the actual empty "container" for your Django app.

1. Open **MySQL Workbench**.
2. Click the **`+`** icon next to "MySQL Connections" to create a new connection.
3. Name it `Local` and set:
   * **Hostname:** `127.0.0.1` (or `localhost`)
   * **Port:** `3306`
   * **Username:** `root`
4. Click **Test Connection**, enter the root password you set in Step 1, and save it.


### Step 3: Configure Django `local_settings.py`

Open your Django project and find the `DATABASES` setting. Replace the default SQLite configuration with your new local setup:

#### For MySQL:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'USER': 'root',
        'PASSWORD': 'mysecretpassword',  # Your database password
        'HOST': '127.0.0.1',             # Localhost
        'PORT': '3306',                  # Default MySQL port
    }
}
```



### Step 4: Migrate

Since you already have the Django schema ready to go, open your terminal, navigate to your project directory containing `manage.py`, and run:

```bash
python manage.py migrate
```

Once `migrate` runs successfully, you can go back into MySQL Workbench, refresh your schemas, and you'll see all of Django's auth tables alongside your custom app tables neatly generated.


## Populating the Database - Legacy Data

You will need to have the CSV files containing the transformed data in the CSV folder, and the link table in the catalogue/management/commands folder for this to work. If you need access to this data please contact one of the backend team (Fehings, Ettie, Caitlin, Landy).

Once the data is in place, activate the virtual environment and run `python manage.py import_all`

Then need to link the tables with: `python manage.py link_all`

This should add and link the data so it will appear in the localhost version of the site. 


## Populating the Database - Randomly generated data

This is for populating the database with fake randomised data.

### Requirements

To generate follow the instructions to install it from:

https://github.com/Brobin/django-seed


### Generating randomised fake data

Then use the command in a terminal within the claytontv folder:

`python manage.py seed catalogue --number=15`

Where the number is the number of entries to create. 

### Troubleshooting

You may first need to install python_seed and django_seed, and if prompted, psycopg2 with pip

### Adding data manually (if you would like real video examples)

Launch the server (`npm run dev` in one terminal, `python manage.py runserver` in another) and go to the localhost page prompted from the python launch (e.g.  http://127.0.0.1:8000/ ). Click in the address bar in your browser and add 'admin' to the end of the localhost address ( http://127.0.0.1:8000/admin) this will take you to the django admin page. 

You can then enter your admin login details to access this page and it will show you the contents of your local database. You can manually add new entries to the database from this page. (For instructions on getting admin login details for this page please see the 'viewing the database' section of the Database wiki page.
