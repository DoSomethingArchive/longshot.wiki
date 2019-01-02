Sometimes we may have to delete users for GDPR reasons (or other outlier reasons). As user deletion does not come up very often (I think we have only done 4 at the time of writing this) we have not built this into the app and do all user deletion manually. It is very important to document exactly what steps you took as that will be the only record. The following tables will need to be referenced when deleting a user:

- `applications`
- `nominations`
- `password_resets`
- `profiles`
- `races`
- `ratings`
- `recommendations`
- `users`
- `winners`

Steps to delete a user:

1. Make a note of the user `id` and `email`, you will need these.
2. Search `applications` by `user_id`. If there is an application, make a note of the `id` and `scholarship_id`.
3. Search `nominations` by `nom_email` for the user email address. Remove the nomination if there is one.
4. Search `password_resets` by `email` for the user email address. Remove the reset token if there is one.
5. Search `profiles` by `user_id` and make a note of the profile id.
6. Search the `races` table by `profile_id` and remove any matching entries.
7. Return to the `profiles` table and remove the profile.
8. Search the `ratings` table by `application_id`. Remove the rating if there is one.
9. Search the `recommendations` table by `application_id`. Remove any matching entries.
10. Search the `winners` table by `user_id` and `scholarship_id` (from the `applications table). If there is a matching entry, remove it.
11. Return to the `applications` table and remove the entry.
12. Return to the `users` table and remove the entry.

You've successfully removed the user!