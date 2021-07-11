By default this app uses a Sqlite database. However, in production I recommend using PostgreSQL.

## Creating the Migration Repository

You should only need to do this once.

```bash
$ pipenv run flask db init
  Creating directory /DevLog/migrations ...  done
  Creating directory /DevLog/migrations/versions ...  done
  Generating /DevLog/migrations/script.py.mako ...  done
  Generating /DevLog/migrations/env.py ...  done
  Generating /DevLog/migrations/README ...  done
  Generating /DevLog/migrations/alembic.ini ...  done
  Please edit configuration/connection/logging settings in '/DevLog/migrations/alembic.ini' before
  proceeding.
```

## Database Migration

```bash
$ pipenv run flask db migrate -m "users table"
INFO  [alembic.runtime.migration] Context impl SQLiteImpl.
INFO  [alembic.runtime.migration] Will assume non-transactional DDL.
INFO  [alembic.autogenerate.compare] Detected added table 'user'
INFO  [alembic.autogenerate.compare] Detected added index 'ix_user_email' on '['email']'
INFO  [alembic.autogenerate.compare] Detected added index 'ix_user_username' on '['username']'
  Generating /DevLog/migrations/versions/7d9300924302_users_table.py ...  done
```

## Database Upgrade

```bash
$ pipenv run flask db upgrade
INFO  [alembic.runtime.migration] Context impl SQLiteImpl.
INFO  [alembic.runtime.migration] Will assume non-transactional DDL.
INFO  [alembic.runtime.migration] Running upgrade  -> 7d9300924302, users table
```