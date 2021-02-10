Weds, 10 Feb
- Lucy
- Melissa: wrote a dummy failing test, but encountered this error "Creating test database for alias 'default'...
Got an error creating the test database: permission denied to create database". Going into PSQL and adding this command `ALTER USER postgres CREATEDB;` worked. Thank you to [StackOverflow](https://stackoverflow.com/questions/14186055/django-test-app-error-got-an-error-creating-the-test-database-permission-deni). 