## Dependencies

Install the following dependencies via your system package manager:
- PostgreSQL
- Ruby
- Bundler
- Foreman
- COIN-OR CBC

## Development Environment

```sh
# Modify contents as needed
cp .sample.env .env 

# Install application's Ruby dependencies
bundle install 

# Creates application database
foreman run rake db:create 

# Runs pending migration against application database
foreman run rake db:migrate 

# Parse Procfile and runs the commands
foreman start 
```

All config variables are exposed via environment variables that are stored in `.env`.
The `foreman` command auto-loads `.env` into whichever command you pass into it. ie.
`foreman run rails c` will load the correct `DATABASE_URL`. An example of what your `.env` file should look like can be seen at `.sample.env`.

Further Reading:
- https://devcenter.heroku.com/articles/heroku-local
- http://12factor.net

## Production Environment

This application is currently deployed to Heroku. It uses `heroku-buildpack-apt` to install COIN-OR CBC onto Heroku's Cedar runtime when the application is deployed.

To deploy, add the Heroku git repository as a remote:
```sh
git remote add heroku <git repo here>
```

And push the master branch to the Heroku remote:
```sh
git push heroku master
```

The application will be built and deployed.

Further Reading:
- https://devcenter.heroku.com/articles/getting-started-with-rails4

## Modifying the Application For Future Terms

Currently the `CourseSyncJob` contains a method called `course_whitelist`. When modifying the application for use in future terms, edit the return value in this method. This prevents the scraper from traversing the entire OSU Course Catalog site and significantly increases performance and reduces storage space. Nicole Thompson should be able to provide you a list of which courses will be necessary for a given term.

## Administrating the Application For Future terms

All the should be necessary is to update the "Current Term" field via the Settings page and to re-sync the application with the OSU Course Catalog (via the same page). As new TAs entire the system, their FTE values will need to be updated accordingly. Similarly, as TAs leave the university, they will need to be marked as inactive (or deleted from the system).