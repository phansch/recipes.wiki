Mainly see https://devcenter.heroku.com/articles/heroku-postgres-backups

* Check `heroku pg:backups --app best-cooking-recipes` for backup status
* Use `heroku pg:backups:restore <backup_id> DATABASE_URL --app best-cooking-recipes`