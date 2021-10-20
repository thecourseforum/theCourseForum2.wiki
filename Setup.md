## Setup
### MacOS and Linux Setup
1. Install git, docker, and docker-compose
    - https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
    - https://docs.docker.com/install/
    - https://docs.docker.com/compose/install/
2. Clone the git repository and cd into the project folder
    ```
        git clone https://github.com/thecourseforum/theCourseForum2.git
        cd theCourseForum2
    ```
3. Download the [project secret keys](https://drive.google.com/file/d/1vwPpugcniPo-gq3J8RQzluJdSHkzIfad/view?usp=sharing). Make sure it is named `.env`, and put it in the project base directory `theCourseForum2/`
4. In the `theCourseForum2/` directory, run `docker-compose up` to start your Docker containers (tCF Django app and database)
5. Download a copy of the database from [Google Drive](https://drive.google.com/file/d/1S9GNFydvw6ZZW0AGHy6zyTLl-pvyIT8Q/view?usp=sharing)
    - put this into the base `theCourseForum2/` directory
6. Once the Django server is done loading (i.e. when you see `tcf_django | Watching for file changes with StatReloader`), open a second terminal, cd into `theCourseForum2/`, and run the following two lines of script to set up your database, one at a time:
    ```
    docker exec -i tcf_db psql tcf_db -U tcf_django -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
    docker exec -i tcf_db psql tcf_db -U tcf_django < [DB_NAME]
    ```
    **NOTE**: `[DB_NAME]` should be replaced with the latest DB file (e.g. `launch.sql`)
7. Go to http://localhost:8000 in your browser and make sure everything works!
    - Note: You may have to rebuild your Docker images with `docker-compose down` then `docker-compose up --build`.
8. Enter the command `git config --local core.hooksPath .githooks/` at the repo root. This will set up pre-commit checks (autoformatting, linting, tests) that will only allow you to commit changes that pass our CI checks.
### Windows Setup
1. Install [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
2. Find your Windows version by looking for `System Information` in your settings.
    - If you're using Windows 10 Pro, Enterprise, or Education, then follow [these instructions](https://docs.docker.com/docker-for-windows/install/) to install Docker Desktop, which comes with Docker and Docker Compose. A free copy of Windows 10 Education is available from UVA.
    - If you're using Windows 10 Home (Version 1903, Build 18362 or above), which is what comes with most laptops, then follow [these instructions](https://docs.docker.com/docker-for-windows/install-windows-home/). The setup is a bit more complicated because you'll first need to setup [WSL 2](https://docs.microsoft.com/en-us/windows/wsl/install-win10#manual-installation-steps). WSL, or Windows Subsystem for Linux, is like a Linux virtual machine that runs in the command line (meaning there's no GUI). It allows Docker to run by using Linux behind the scenes. Check out the [VS Code instructions](https://code.visualstudio.com/docs/remote/wsl) to learn how to develop with WSL (optional).
3. Proceed at step 2 in **MacOS and Linux setup**