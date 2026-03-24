1) Environment Configuration

Create a .env file in the root directory with the following variables:

POSTGRES_DB=database

POSTGRES_USER=neeraj

POSTGRES_PASSWORD=secretpassword

POSTGRES_PORT=5432

These variables configure the database name, credentials and exposed port.


2) Start the Database

Run the following command:

docker compose up -d

This will:

Pull the PostgreSQL image

Create a container

Configure credentials

Create a persistent volume

docker ps

3) To stop the container:

docker compose down

The database data will remain stored in the Docker volume.