We inherited a project that was designed to run on Heroku. Since we probably won't be deploying back to Heroku, here is how to set up postgres on your local machine:

1. Install postgres (Mac people: It's probably on homebrew or something)
2. Create a user in postgres 
   1. On my Linux machine, I become the postgres system user with "sudo su postgres"
   2. "createuser Skeddit -W" (this will prompt for a password)
3. Create a db in postgres
   1. "createdb -O Skeddit Skeddit"
4. Before starting Rails/Rake, always set environment variable "DATABASE_URL" to the following format: "postgres://\<username\>:\<password\>@\<host\>/\<dbname\>" using export or similar.