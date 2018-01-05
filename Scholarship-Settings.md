There are some settings that apply to the whole site, and there are some that have to be setup for each individual scholarship. These are the scholarship settings. To get to the scholarship settings, visit `admin/scholarship`. Here, you can edit the current scholarship, create a new scholarship, or choose a scholarship from the list to edit.

These settings must be filled in for each new scholarship and will NOT be persisted year after year.

***

### Scholarship Title

The title of the scholarship. This is the title that will appear in the list of scholarships at `admin/scholarship`. This is internal facing.

***

### Description

A brief description of the scholarship. This is internal facing.

***

### Address emails are sent from

This is the address that almost all emails come from. The only emails that do NOT use this address are password reset emails, which use `EMAIL_ADDRESS` in the `.env` file. To update the password reset email address, post a message in [#scholarships-app](https://dosomething.slack.com/messages/C03T8SDMW).

***

### Name emails are sent from

This is the name that almost all emails come from. The only emails that do NOT use this name are password reset emails, which use `EMAIL_NAME` in the `.env` file. To update the password reset email name, post a message in [#scholarships-app](https://dosomething.slack.com/messages/C03T8SDMW).

***

### Scholarship Amount $

The amount that the scholarship is for. This is internal facing.

***

### Application Start date

The date that the application opens. This is the date that visitors to the site will be able to create an account and begin their application process. No accounts may be created prior to this date.

***

### Application End date

The date that the application returns to the closed state. At this time, no new applications may be started. This date is internal facing.

***

### Nomination End date

When the nomination period ends. Nominations should be submitted prior to this date.

***

### Winners Announced Date

This is the date that the winner's gallery switches over to reveal the winners from the last scholarship that closed.

***

### Minimum Age

Minimum age of an applicant. This is internal facing.

***

### Maximum Age

Maximum age of an applicant. This is internal facing.

***

### Minimum number of Recommendations

An applicant needs at least this number of completed recommendations for their application to be able to be marked as "completed."

***

### Maximum number of Recommendations

An applicant can optionally have up to this many recommendations filled out.

***

### GPA Minimum

The minimum acceptable GPA. Applicants who submit their app with a GPA lower than this number will automatically be marked as "no." This is internal facing.

***

### Accomplishments Label

"Accomplishments" is merely a suggestion. This is the first question on the application and is displayed with a text area box.

***

### Activities Label

"Activities" is merely a suggestion. This is the fifth question on the application and is displayed with a text area box. It follows the accomplishments question, GPA, test type, and test score.

***

### Participation Label

"Participation" is merely a suggestion. This is the sixth question on the application and is displayed with a text area box.

***

### Essay 1 Label

This is the seventh question on the application and is displayed with a text area box.

***

### Essay 2 Label

This is the eighth question on the application and is displayed with a text area box.

***

### Extra Questions

There are five extra questions that admins may choose to include or not. The admins simply input their additional questions into the extra question fields (they may use none, some, or all). Then, the added questions show up to the applicants between the test score question and the activities question. If the admin does not fill out any of the extra question boxes, no extra questions will show up to the applicants. The questions will be mandatory for the applicants to answer.

***

### Allow applicants to upload images

If checked, there will be a file uploader on the application and applicants will be able to optionally upload images. Only check this box if you are going to use the images.

***

### Recommendation Rank Character Label

This is the first question the recommender will answer. They will rank the applicant based on the question using a dropdown menu with choices of: Top 10%, Top 25%, Top 50%, Bottom 50%, Bottom 25%, Bottom 10%.

***

### Recommendation Rank Additional Label

This is another question like the one above.

***

### Recommendation Essay 1 Label

This is an essay question that the recommender will answer about the applicant.

***

### Display optional recommendation question

Whether or not to display an additional recommendation question. If checked, the below question will appear with a smaller text box.

***

### Recommendation Optional Question Label

The label to appear with the smaller text box. This must be filled in if the above box is checked.

***

### Hear about this options (comma separated list)

The final question on the application is "How did you hear about this scholarship? (optional)." This question is ALWAYS optional. The items in your comma separated list will make up the dropdown options.