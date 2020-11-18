Check if Postgres have been install :

```
psql --version
```

Else, [install Postgres](http://postgresguide.com/setup/install.html).

Launch your terminal Postgres as a user postgres :

```
sudo -u postgres -i
psql
```

or, macOS :

```
psql postgres
```

In Terminal Postgres, create a user and databases for your application :

```sql
CREATE DATABASE chat_app_db;
CREATE USER chat_app_db_user WITH ENCRYPTED PASSWORD 'password';
GRANT ALL PRIVILEGES ON DATABASE chat_app_db TO chat_app_db_user;
```