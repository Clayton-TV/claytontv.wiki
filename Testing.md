# Testing

This page explains how to run tests. 

### Running automated tests

Tests can be manually run from the command line with `python manage.py test`.

Tests will be automated, and should run on every pull request (once this is set up!)

### Setting up automated tests

We think these should be picked up so long as they are written as classes that inherit from django TestCase. To ensure it is django test case used make sure there is an import in the form `from django.test import TestCase`.

### Testing a local change, or testing for reviewing pull requests

It is always good to render a change locally to ensure there are no unexpected issues.
Follow the instructions for local development setup if you haven't already.

NB: Always start by activating the local environment:
`eval $(poetry env activate)`

For a local change:

If there have been any database changes, run:
```bash
python manage.py make migrations
python manage.py migrate
poe dev
```

Then open localhost:8000 in a browser to view the rendered site.

For testing a PR:

Checkout the relevant branch with:

```bash
git fetch <branchname>
git checkout <branchname>
git pull 
```
Then run tests (as above) and render the site to test:

```bash
python manage.py make migrations
python manage.py migrate
poe dev
```

Then open localhost:8000 in a browser to view the rendered site.


