## Common Issues and Fixes

### Database Issues
If the 'Browse Courses' page isn't loading, try the following:
1. Check to see if postgres is running
    ```
    docker-compose exec db bash            # Exec into db container
    ps auxwww | grep postgres               # Check postgres processes
    ```
    If it outputs only one line, postgres is not running. 
    - MacOS: Restart it with Homebrew: `brew services start postgresql`
    - Linux: `sudo service postgresql restart`
2. There may be a Django migration issue. See the section below this for details.
3. If all else fails, reset the development database by dropping the table and re-running the Setup instructions.
    First run `sudo docker exec -it tcf_db psql -U tcf_django tcf_db` which will put you into the Postgres terminal (no message will be given)
    ```
    SELECT pg_terminate_backend(pg_stat_activity.pid)
    FROM pg_stat_activity
    WHERE pg_stat_activity.datname = 'tcf_db'
    AND pid <> pg_backend_pid();
    ```
    Exit the terminal with Ctrl-C or Ctrl-D
    Then run the following commands to drop and recreate the database
    ```
    sudo docker exec -i tcf_db dropdb -U tcf_django tcf_db
    sudo docker exec -i tcf_db createdb -U tcf_django tcf_db
    ```

### Django Migration Conflicts
After we removed the migrations folder from the `.gitignore` file, you may experience migration issues when you merge different branches where the models (database tables/columns) have been modified. Try the following to resolve the issue:

#### Local Development:
1. Delete everything in tcf_website/migrations EXCEPT for `__init__.py`.
    - If you accidentally delete this file, recreate an empty file with the same name. Migrations will not update without this file.
2. Delete everything in your `__pycache__` directories
3. While your container for the Django application is running, re-run migrations commands below:
```
docker-compose exec web bash
python3 manage.py makemigrations
python3 manage.py migrate
```
4. If all else fails, reset the development database by dropping the table and re-running the Database Setup instructions.

    First run `sudo docker exec -i tcf_db psql -U tcf_django tcf_db` which will put you into the Postgres terminal (no message will be given)
    ```
    SELECT pg_terminate_backend(pg_stat_activity.pid)
    FROM pg_stat_activity
    WHERE pg_stat_activity.datname = 'tcf_db'
    AND pid <> pg_backend_pid();
    ```
    Exit the terminal with Ctrl-C or Ctrl-D
    Then run the following commands to drop and recreate the database
    ```
    sudo docker exec -i tcf_db dropdb -U tcf_django tcf_db
    sudo docker exec -i tcf_db createdb -U tcf_django tcf_db
    ```

### `Bad Request (400)` everywhere on dev/prod
If this doesn't happen locally but happens on all pages, this is likely because `ALLOWED_HOSTS` is not set properly in the settings module.
