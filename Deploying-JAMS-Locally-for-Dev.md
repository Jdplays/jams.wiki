
This guide will explain how to deploy JAMS locally for development purposes

## Deploy a DB and S3 Bucket
First you need to deploy a DB. I will use and recommend PostgreSQL. You can deploy this however you want to, but i will be using docker to have it easily destroyed and recreated. If using docker, you can use this compose file:

```yaml
services:
  jams-dev-db:
    image: postgres:13
    container_name: jams-dev-db
    restart: unless-stopped
    ports:
      - 5432:5432
    environment:
      POSTGRES_USER: jams
      POSTGRES_PASSWORD: jams
      POSTGRES_DB: jams-main
    volumes:
      - /path/to/db:/var/lib/postgresql/data
  jams-dev-minio:
    image: "minio/minio:latest"
    container_name: jams-dev-minio
    restart: unless-stopped
    command: minio server /mnt/data --console-address ":9001"
    ports:
     - 9000:9000
      - 9001:9001
    environment:
      - MINIO_ROOT_USER=jams
      - MINIO_ROOT_PASSWORD=jamsminiopassword
    volumes:
     - /path/to/minio_data:/mnt/data
```
The only thing you need to change is `/path/to/db` and `path/to/minio_data`. This will be somewhere on your filesystem to allow the db data to be persistently stored. Username and password are fine to stay as they are as this is only for development. But these should be changed in production.

## Add the DB and Bucket to a .env file
For the next steps, you need to go into the project directory in your terminal. This can be via the system terminal or your IDE's terminal.
```bash
cd /path/to/project
```

In order to locally run JAMS in your code editor, you need to define the endpoints of your DB and local S3 bucket.

You just need to add a `.env` file in the root of the project (same directory that `entrypoint.sh` is in).
You only need to add DATABASE_URL and MINIO_ENDPOINT. By default in the code, they are `jams-db` and `jams-minio` respectively. This is because it can use the docker network to communicate. This needs changed to the host name of where the DB and MinIO server you deployed in the previous step is hosted. So if you deployed in on your local machine, you just need to use `127.0.0.1` as your hostname. The DB has a few extra bits in its path, but you only need to worry about the hostname. In this example, i will use `127.0.0.1`:
```env
DATABASE_URL=postgresql://jams:jams@127.0.0.1:5432/jams-main
MINIO_ENDPOINT=127.0.0.1:9000
```

## Prepare your environment

**Install Python packages**
If you haven't done already, create a python virtual environment with:
```bash
python3 -m venv venv
```
Then open it with:
**MacOS/Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
.\venv\scripts\activate
```

Then you need to install the python libraries from the requirements.txt file. Run:
```bash
pip install -r requirements.txt
```

**Install NodeJS packages**
First make sure you have NodeJS and NPM installed on your machine. You can follow this:
https://docs.npmjs.com/downloading-and-installing-node-js-and-npm

Once you have NodeJs and NPM installed, you can install the packages, using the following command:
```bash
npm i
```


## Prepare the DB
Before you can run the app, you have to prepare the database and setup migrations.

**NOTE: Make sure the DB is fully up and running before doing this step. The logs should say something along the lines of "database is ready to accept connections"**

First we will initialise the database with all the tables and get it ready for its first "migration"
Run the following command:
```bash
flask db init
```

Next we will create the first migration. This will be important for later.
```bash
flask db migrate -m "Initial Migration"
```
The text at the end can be anything, but since this is the initial migration, ill make it that.

Then upgrade the DB with this migration:
```bash
flask db upgrade
```

At this point, the DB should be initialised and ready for use by our app. But before running the app, We will seed the database and add a few default entries like users. To do this, we need to run a few python commands inside flask.

First we need to open the flask shell:
```bash
flask shell
```
This will open a shell inside flask where we can write line by line a short python program. Make sure to type each line correctly before hitting enter and going to the next line.

```bash
from jams import create_app, seed_database
app = create_app()
seed_database(app)
```

Once that is done, you can exit the flask shell with `quit()`

## Compile the applications Typescript files into JavaScript for web
This project uses typescript to write the frontend for type safety. However we browsers expect JavaScript. Before you can run the application, you have to compile the TypeScript into JavaScript.

To do this, run the following command:
```bash
npm run build
```

This will build the TS files into JS files and create mapping files so you can debug in the browser. This command will also sit open and watch for changes and then build them. So when you save a file, it will automatically build the changes for you.

## Run the application
At this point, the database should be stood up, initialised, migrated, seeded with some default values and the Typescript converted to JavaScript. Now the only thing left to do is run the app.

First I would suggest to open another terminal tab so your Typescript build command can continue to be watching.
To start the app, you can simply run:

**MacOS/Linux:**
```bash
./app.py
```

**Windows:**
```bash
.\app.py
```

That should load up the app and you should be able to access it at `127.0.0.1:5000`


## Updating Database tables
If during your development you need to update the database to add new tables or columns and you don't want to destroy and rebuild the database, you can use the migration tool we set up earlier in this guide.

Once all your code changes are done and saved, you can run these commands:
```bash
flask db migrate -m "migration message"
flask db upgrade
```

Then to re-seed the DB, open the flask shell

```bash
flask shell
```
This will open a shell inside flask where we can write line by line a short python program. Make sure to type each line correctly before hitting enter and going to the next line.

```bash
from jams import create_app, seed_database
app = create_app()
seed_database(app)
```

Once that is done, you can exit the flask shell with `quit()`

As long as your code is valid, this should update the DB with your new tables/columns.