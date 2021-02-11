Weds, 10 Feb
- Lucy: initially had problems with the app not adding food or walks.  The initial post worked, but all subsequent ones failed.  It transpired that our app doesn't work on Firefox!  Loaded the webpage in Chromium and all okay.
- Melissa: wrote a dummy failing test, but encountered this error "Creating test database for alias 'default'...
Got an error creating the test database: permission denied to create database". Going into PSQL and adding this command `ALTER USER postgres CREATEDB;` worked. Thank you to [StackOverflow](https://stackoverflow.com/questions/14186055/django-test-app-error-got-an-error-creating-the-test-database-permission-deni). 

Thurs, 11 Feb
- Georgie:
- Mel: We used this [tutorial](https://www.valentinog.com/blog/testing-django/) to understand what we need to test and learned that we need to test our views. You should test all aspects of your own code, but not any libraries or functionality provided as part of Python or Django.

Useful Links:
https://medium.com/plusteam/pytest-beginners-guide-9fb9451706bf
https://www.youtube.com/watch?v=_rLPDxpXIFc
https://www.obeythetestinggoat.com/book/chapter_post_and_database.html