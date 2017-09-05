Keep in mind that admins can always use the "whitelabel" link in #scholarships-app as a sandbox to make test and experiment with how things work. Login instructions are in Lastpass under "Longshot Whitelabel"

Steps to Launch:

1. Deploy latest code to the production instance for the scholarship that is launching.
    - Detailed instructions about how to deploy go here (TODO: Katie can write this up after she is walked through the current process)
2. Back up the database
3. Run the artisan command to delete all of last year's applications (this does not affect the winner's gallery)
    - `php artisan wipe:applicants`
4. Turn on the queue to send emails
    - I know the `php /var/www/scholarship-application-app/current/artisan queue:work --daemon --sleep=5 --tries=1` command is used (TODO: additional instructions here such as where to run this?)

Steps to Close:

1. Admins set all the dates of when nominations and applications close. At that time, the app will automatically disable new applications or nominations from being submitted. The option to do these things will disappear from the homepage.
2. Generally we also stop the queue since it is not being used. If admins wish to send out any emails, they will need to notify the tech team so that we can re-start the queue.
    - Stopping the queue: TODO: how to stop the queue goes here
    - To restart the queue, follow the instructions in Step 4 above