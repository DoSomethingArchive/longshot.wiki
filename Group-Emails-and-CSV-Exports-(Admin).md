**Export title** is the title on the download button at `/admin/applications/export`. The send email button on that page will send the pre-written email to everyone in that csv. To write that email, head to `/admin/email` and scroll down to "Group Emails." There you will see the **group email titles** listed below and can write the subject and body of the emails. Both fields accept markdown. You may use tokens in these emails. To see which tokens you may use, look under "Group Emails" on [this page](https://github.com/DoSomething/longshot/wiki/Email-Tokens). Any tokens that say "if available" are not guaranteed to be available. To see if a particular email has the given token, download the csv and see if there is a column title that matches the token. If there is, it is available, if not, it is not. If you use an unavailable token, the token itself will appear in your email.

***

**Export title**: Submitted Apps, no completed recs

**Group email title**: submitted_blank_rec 

- Applicants who have submitted their application and asked for at least one recommendations, but the minimum number of recommendations has not been filled out yet.
- Can include applicants who are also nominees.

***

**Export title**: Submitted Apps, no requested recs

**Group email title**: submitted_no_rec

- Applicants who have submitted their application and have not asked for any recommendations yet.
- Can include applicants who are also nominees.

***

**Export title**: Incomplete Apps

**Group email title**: incomplete_apps

- Applicants who have started the application portion of the process, but have not submitted it yet.
- Can include applicants who are also nominees.

***

**Export title**: Nominated, no app

**Group email title**: nominated_no_app

- Nominees who have not started the application process at all.

***

**Export title**: Completed Apps

**Group email title**: completed_apps

- Applicants with an application status of completed.
- Can include applicants who are also nominees.

***

**Export title**: Requested Recs, not complete

**Group email title**: rec_requested_not_finished

- Recommenders who have not filled out their recommendations yet. This is per application and includes the name of the applicant. Recommenders who have been requested by multiple applicants and not filled our any of their recommendations will appear on the list more than once, with each applicant.

***

**Export title**: Nominators

**Group email title**: nominators

- People who have nominated someone to apply for the scholarship. They will only appear on the list once, no matter how many people they nominated.

***

**Export title**: Nominees

**Group email title**: nominees

- People who have been nominated to apply for the scholarship. They will only appear on the list once, no matter how many people nominated them.

***

**Export title**: Recommenders

**Group email title**: recommenders

- People who have been asked to fill out recommendations. They will only appear on the list once, no matter how many applicants asked them for recommendations.

***

**Export title**: Completed apps by first name and email

**Group email title**: completed_apps_by_first_and_email

- First name and email address of applicants whose application is completed.
- Can include applicants who are also nominees.

***

**Export title**: Incomplete apps by first name and email

**Group email title**: incomplete_apps_by_first_and_email

- First name and last name of applicants with submitted but not completed applications.
- Can include applicants who are also nominees.

***

**Export title**: Applications marked yes

**Group email title**: yes_applicants

- Name, gender, state, zip, race, activities, link to application of applicants rated "yes."
- Can include applicants who are also nominees, if they are also marked as "yes."

***

### Exports with no emails
These exports are to be downloaded only.

**Export title**: Demographic Data

- First name, last name, city, state, zip, gender, school, how they heard about the scholarship, test type and score, gpa, race from all users. If we do not have data for a user for a particular column it is left blank.

**Export title**: Yes Applicants Full Data

- Every piece of information the user and their recommenders filled out. The full user data, profile, application, and recommendations. By default, there are columns for 4 recommendations because that is the maximum number that any user could have. Any unused recommendations are blank.

**Export title**: All Applicants Full Data

- Same as "Yes Applicants Full Data" but also includes an additional column "Rating" for the yes/no/maybe rating given to the user by admins. Any columns for data that the user has not filled out are left blank. This includes all applicants in the system who have started the process. This does NOT include nominees who never came to the site to create an account.

**Note**: Exports should be fairly clean with data matching in rows. The Yes and All Applicants Full Data queries flatten the data and replaces tabs and newlines with spaces and replaces commas with ;  - scroll through the entire query to see more details on this!