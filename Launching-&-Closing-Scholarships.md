Keep in mind that admins can always use the "whitelabel" link in [#scholarships-app](https://dosomething.slack.com/messages/C03T8SDMW) as a sandbox to make tests and experiment with how things work. Login instructions are in Lastpass under "Longshot Whitelabel"

**Steps to Launch:**

1. Deploy latest code to the production instance for all instances. This will help us regulate the environments.
    - Head to the Wercker page for Longshot
    - Click into the latest deploy to Whitelabel
    - Using the "Actions" dropdown, choose which environment to deploy to next and deploy
2. Back up the database
    - Be in this directory: `/var/www/scholarship-application-app/current` (if you end up in one of the releases folders when you switch users, that is okay too)
    - Be the `dosomething` user
    - Run this:
        - `php artisan backup:run`
        - This will send a backup to AWS and will save a local backup as well. The local backup will be in `storage/app/{sitename}` and will the titled with today's date
3. Download all the CSVs from last year in case someone ends up needing them later. Run the artisan command to delete all of last year's applications, nominations, profiles, races, ratings, recommendations, recommendation tokens, and users (this does not affect the winner's gallery and will maintain existing admins)
    - `php artisan wipe:applicants`
4. Turn on the queue to send emails
    - Run this:
        - `/usr/bin/python /usr/local/bin/supervisord` (you might need to run with `sudo`)
    - To see that the queue is running, run this:
        - `ps aux | grep queue`
        - You should see this process:
```
root      3863  0.3  0.7 289408 29024 ?        S    15:35   0:00 php /var/www/scholarship-application-app/current/artisan queue:work --daemon --sleep=5 --tries=1
```

DB Refreshes
- Just run a SQL dump from the production database and use that to overwrite the data in Whitelabel.

**Steps to Close:**

1. Admins set all the dates of when nominations and applications close. At that time, the app will automatically disable new applications or nominations from being submitted. The option to do these things will disappear from the homepage.
2. Generally we also stop the queue since it is not being used. If admins wish to send out any emails, they will need to notify the tech team so that we can re-start the queue.
    - To restart the queue, follow the instructions in Step 4 above