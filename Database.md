The AI uses a SQLite 3 database with the Python sqlite3 module. The database is saved in `ai.db` right next to `ai.py`.

# Migration
As the requirements for this project are changing and it can maybe never be considered 'done', we assume that the schema of our database will be changing over the course of time.

To ensure, that we can change the schema and every developer and the server can get up to date as easily as possible, we decided to build a simple versioning system for the schema.

## Migration files
Changes to the schema are written in sql files in (res/db/migrate) and have each a prefixed number. These numbers indicate the order in which they are to be executed.

Every schema change has to be written in its own file.