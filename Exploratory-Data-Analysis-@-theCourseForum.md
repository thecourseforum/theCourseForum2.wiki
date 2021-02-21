This page is a **work in progress,** started at the Feb '21 code jam to provide some basic tools for conducting exploratory data analysis on our reviews. If you have any questions, reach out to [@joek13](https://github.com/joek13) or [@KartikChugh](https://github.com/KartikChugh).

**Note!** Remember, the data you explore using these methods is only as recent as the data on your machine. If you need up-to-date data, make sure you have a fresh dump from our production database on your local machine.

### Interacting with the data
#### Opening a Django shell
One of the most direct ways to interact with the data is through the Django shell. The Django shell can let you evaluate queries using a regular Python prompt. It's running on your machine, but the environment is identical to that in production.

1. Make sure theCourseForum is running locally and is accessible at `localhost:8000`.
2. In a terminal, enter `docker exec -it tcf_django python manage.py shell`.
3. In the shell, enter `from tcf_website.models import *`. This imports all of the Django ORM models used in our database.
4. Start running queries! To whet your appetite, try `Instructor.objects.get(first_name = "Louis", last_name = "Bloomfield").average_rating()`. You should see the average rating for Lou Bloomfield.

#### Opening a `psql` shell
If you need to interact with the PostgreSQL database directly, you can also do this! In general, the Django ORM acts as an abstraction over SQL, so you'll never have to worry about the database. But sometimes, looking behind the curtain can be valuable. To connect to the running Postgres server in your docker container:

1. Make sure theCourseForum is running locally and is accessible at `localhost:8000`.
2. In a terminal, enter `docker exec -it tcf_db  psql -h localhost -p 5432 -U tcf_django -d tcf_db`.
3. Let's look at the SQL tables in our database! Try running `\dt` and see what happens.

#### Dumping the database as CSV
You might want to explore the data in another environment, like a standalone notebook or on Colaboratory. Data scientists in these environments tend to be most familiar with CSV files. You can generate a dump of your local database as a CSV file using the following command:
```
docker exec -it tcf_db  psql -h localhost -p 5432 -U tcf_django -d tcf_db -c "COPY tcf_website_review TO STDOUT CSV HEADER" > reviews.csv
docker exec -it tcf_db  psql -h localhost -p 5432 -U tcf_django -d tcf_db -c "COPY tcf_website_course TO STDOUT CSV HEADER" > courses.csv
docker exec -it tcf_db  psql -h localhost -p 5432 -U tcf_django -d tcf_db -c "COPY tcf_website_coursegrade TO STDOUT CSV HEADER" > grades.csv

```
(The first command generates a dump for the table `tcf_website_review`, which contains information about all the `Review` instances. You can get information for other models by changing the table name to something else.)

Once you have your `.csv` files dumped, try loading them into the [tCF Data Playground](https://colab.research.google.com/drive/1bOE0roDsOXGsglKBpcCNYvfANEfbdKk5?usp=sharing) and exploring your data! (Use `File > Save a copy in Drive` so you can input your own database dumps.)