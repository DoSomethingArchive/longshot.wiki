# Overview
In interest of transparency and making our team's work more accessible and digestible to the org, Team Bleed sends out a monthly update to staff (via email) summarizing the work we completed and why it is important to the org. In this email, we only include work done that is relevant to the org at large. Here, we'll post the monthly technical updates specific to the Longshot app. 

## September 2018
- Added failed jobs table migration

## August 2018
- Updates README, .env.example file, and seeds
  - Include one admin@dosomething.org admin account when seeding
  - Locally, we'll be using MAIL_DRIVER=log for emails, so remove all the other email related environment variables
  - Update the seeded scholarship to be currently open so you can immediately create an account and test as an applicant
  - Add some missing steps to the readme
  - Chrome kept trying to translate the Settings page because there was still some Lorem Ipsum on there, so I updated it to include no Latin.
