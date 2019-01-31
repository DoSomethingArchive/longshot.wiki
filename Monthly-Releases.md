# Overview
In interest of transparency and making our team's work more accessible and digestible to the org, Team Bleed sends out a monthly update to staff (via email) summarizing the work we completed and why it is important to the org. In this email, we only include work done that is relevant to the org at large. Here, we'll post the monthly technical updates specific to the Longshot app. 

## January 2019
- Fix for bug where the `$user` variable in the "update application" route was undefined, and so users were unable to upload files to an existing app.
- Fixed builds for this longshot, which were [failing](https://dashboard.heroku.com/apps/longshot-qa/activity/builds/ad305580-60e1-4a39-9c9a-6738986ff585) because of an issue with Gulp introduced in Node 10.15.0. By pinning to the [previously working](https://dashboard.heroku.com/apps/longshot-qa/activity/builds/69196f81-a52b-4b2a-a7cf-af631bebaa7f) Node LTS version (10.14.1), builds [are back to "green"](https://dashboard.heroku.com/apps/longshot-qa/activity/releases/80354e64-a251-4429-9323-4673717a735e).

## December 2018
- Increases timeout for queue processing to 240 seconds to avoid timeout for group email jobs.

## November 2018
- Configured application to run on Heroku – added support for S3 storage (instead of EC2 instance’s filesystem), SQS as a production queue driver, configured New Relic, and updated to run on PHP 7.1 (from 7.0).

## September 2018
- Added failed jobs table migration

## August 2018
- Updates README, .env.example file, and seeds
  - Include one admin@dosomething.org admin account when seeding
  - Locally, we'll be using MAIL_DRIVER=log for emails, so remove all the other email related environment variables
  - Update the seeded scholarship to be currently open so you can immediately create an account and test as an applicant
  - Add some missing steps to the readme
  - Chrome kept trying to translate the Settings page because there was still some Lorem Ipsum on there, so I updated it to include no Latin.
