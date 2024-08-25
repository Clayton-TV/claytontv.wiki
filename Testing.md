# Testing

This page explains how to write and run tests. 

### Running tests

Tests can be manually run from the command line with `python manage.py test`.

Tests will be automated, and should run on every pull request (once this is set up!)

### Setting up tests

We think these should be picked up so long as they are written as classes that inherit from django TestCase. To ensure it is django test case used make sure there is an import in the form `from django.test import TestCase`.

