## Jan 09, 2020

### Gets the top modules used by Python projects in GitHub

1. Uses GitHub API to get the top starred Python projects from GitHub

      * Query parameters:- Language: Python, archieved: False

      * The repos will be sorted in descending order of the star count.

      * The 'name', 'description', 'url', 'forks', 'stars', 'last_pushed date', 'no. of contributors' of the projects are collected in a csv     file


2. Using the url of the projects stored in the csv, the requirements file for the project is scanned and all the modules are stored in a database

3. The count of each module in the database is obtained. The module names and the number of occurrences of the module is stored in descending order in a csv file


### How to run?

* The database is hosted on Heroku. 

* The constants.py file contains the file names for the csv files (you can change the file names here) and the GitHub API url.
       
      projects_info_file - to store all the project details retrieved using GitHub API
       
      modules_file - the output file that contains the modules and count in descending order.

* credentials.py - Generate your Personal Access Token from GitHub and use it here

      How to generate Personal Access Token - https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token


* Run the app.py file

Note:

To run the app using your local database

* Change the db credentials in db_secrets.py

* Run create_db.py to create the db tables with the appropriate schema




 