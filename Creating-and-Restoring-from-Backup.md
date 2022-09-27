# Overview
Codalab has a custom command written for it that creates a database backup, and copies it to the storage you are using under `/backups`. Here's we'll see how to execute and automate that command, and how to restore from one of these backups in the event of a failure.

## Creating Backups
There's a custom command on codabench that we use to create, and upload database backups to storage. It should be accessible from inside the Django container (`docker-compose exec django bash`) with `python manage.py upload_backup`. It optionally takes an argument `backup_path` which is the path relative to your storage bucket, `/backups`. For instance if I pass it as 2022, the backup should goto the folder `/backups/2022` in your storage bucket.

## Scheduling Automatic Backups
To schedule automatic backups, we're going to schedule a daily cronjob. To start, open the cron editor in a shell with `crontab -e`.

Add a new entry like so, with the correct path to `pg_dump.py`:

```bash
@daily /home/ubuntu/codabench/bin/pg_dump.py
```

You should confirm this backup process works by setting some known cronjob time a few minutes in the future and see the dump in storage.

Once done, save and quit the crontab editor, and verify your changes held by listing out cronjobs with `crontab -l`. You should see your new crontab entry.

## Restoring From Backup

Re-install Codabench according to the documentation here:

Once Codabench is re-installed and working, we're ready to restore our database backup. Upload the database backup to the webserver. It should go under the `codabench` install folder in the `/backups` directory. For example your path might look like:
`/Users/ubuntu/codabench/backups`

Once the backup is located in the `/backups` folder, you'll want to get into the postgres container (`docker-compose exec db bash`). Make sure you know your `DB_NAME`, `DB_USERNAME`, and `DB_PASSWORD` variables from your .env.

You can restore two ways. The first would be manually dropping the db, re-creating it, then using pg_restore to restore the data:
```
container$ dropdb $DB_NAME -U $DB_USERNAME
container$ createdb $DB_NAME -U $DB_USERNAME
container$ pg_restore -U $DB_USERNAME -d $DB_NAME -1 /app/backups/<filename>.dump
```

Or, you can let `pg_restore` know to do that for you with a couple of flags/arguments:
```
pg_restore --verbose --clean --no-acl --no-owner -h $DB_HOST -U $DB_USERNAME -d $DB_NAME /app/backups/<filename>.dump
```

The arguments `--no-acl` & `--no-owner` may be useful if you're restoring as a non-root user. The owner argument is used for: ```Do  not  output  commands to set ownership of objects to match the original database.```

The ACL argument is for: ```Prevent dumping of access privileges (grant/revoke commands).```

After running `pg_restore` successfully without errors, you should find everything has been restored to before the data loss.