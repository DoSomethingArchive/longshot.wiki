Keep in mind that admins can always use the "whitelabel" link in [#scholarships-app](https://dosomething.slack.com/messages/C03T8SDMW) as a sandbox to make tests and experiment with how things work. Login instructions are in Lastpass under "Longshot Whitelabel"

**Steps to Launch:**

1. Deploy latest code to the production instance for all instances. This will help us regulate the environments.
   - Go to the "longshot" pipeline and promote QA to production.
2. Back up the database using RDS
    - Login to AWS
    - Go to RDS
    - Click "Databases" in the sidebar
    - Select the instance that you want to back up
    - At the top, click the "Instance actions" dropdown and select "Take snapshot"
    - Enter a name (starting with a letter) for your snapshot and submit
    - Make sure the snapshot finishes and is showing up on the "Snapshots" page
3. Download all the CSVs from last year in case someone ends up needing them later. Run the artisan command to delete all of last year's applications, nominations, profiles, races, ratings, recommendations, recommendation tokens, and users (this does not affect the winner's gallery and will maintain existing admins)
    - `heroku run php artisan wipe:applicants -a APP_NAME_HERE`

DB Refreshes
- Just run a SQL dump from the production database and use that to overwrite the data in QA.

**Coverage**
1. Make sure that Ghost Inspector (or similar) is running and piping into the appropriate Slack channel that checks that the site is up.
2. Make sure that the open and close dates are set on the Tech Dates calendar. Additionally, block off a few days before and after each of these dates to be around for any technical issues.


**Steps to Close:**

1. Admins set all the dates of when nominations and applications close. At that time, the app will automatically disable new applications or nominations from being submitted. The option to do these things will disappear from the homepage.
2. Generally we also stop the queue since it is not being used. If admins wish to send out any emails, they will need to notify the tech team so that we can re-start the queue.
    - To restart the queue, follow the instructions in Step 4 above