Mainly see https://devcenter.heroku.com/articles/heroku-postgres-backups

* Status: Check `heroku pg:backups --app best-cooking-recipes`
* Restore: Use `heroku pg:backups:restore <backup_id> DATABASE_URL --app best-cooking-recipes`