## Features Completed
* Create account
* Log in
* Log out
* Create new events
* View all events the user created
* Modify an event the user created
* Delete events the user created
* Publish a wish list consisting of gifts the user wants to receive
* View total value of the user wishlist
* Update profile info, including personal details and a bio

## Features Not Completed
* Add another user to friends list
* Delete another user from friends list
* A user can set their own personal budget for an event
* Reset password
* Join event as a participant
* select items from their wish list that a user wants others to see for a certain event

## Issues and Steps to Mitigate
1. Heroku deployment issues
> We were able to deploy our initial codebase, but after merging changes from different team members, the deployment failed. This was because we did not have a discussion as a team in the beginning of the project about how we were all going to configure our app for deployment. Some team members used Kamal, while others did not. Ultimately, we realized that the way that Kamal was set up made it incompatible with Heroku. To resolve this, we had to completely change our app's structure to successfully deploy, which prevented us from working on other user stories. This issue could have been avoided if we agreed as a team beforehand on the structure of our app. This also could have been avoided by deploying earlier. We added the workflow to automatically deploy the latest of main branch to heroku, so from next sprint, we could know immediately when we have the problems and fix it on time.

2. .gitignore
> Some team members included .idea files and coverage/ folders in their PRs. When other group members tried to merge their changes to their local branches, their code would not work anymore. We solved this issue by agreeing as a team on what to include in our .gitignore files (.idea files and coverage/ folders, at a minimum). This issue could have been avoided by having this discussion earlier to make sure everyone has the same .gitignore. Next sprint, we will verify that the .gitignore is properly located and configured in everyone's local repos. We also successfully set up automated checks during the PR process to make sure that each merge request fits our standards.

## Database Diagram
<img width="2090" height="1850" alt="image" src="https://github.com/user-attachments/assets/287d580f-f0cc-43c1-aed1-1d796933525e" />

## UI/Storyboard Sketches
<img width="652" height="810" alt="image" src="https://github.com/user-attachments/assets/a62f6b28-a453-4c97-9de1-4258182638e4" />
<img width="693" height="755" alt="image" src="https://github.com/user-attachments/assets/c22d016c-30af-471e-9de4-d77cbf4b2eb0" />

### Stories for this sprint:

![original-3C064F38-38E9-4B42-84F8-C3CD73D4A201](https://github.com/user-attachments/assets/61ce9e95-7277-44d6-b20e-588db72c861a)
![original-50C70396-5B5E-4264-BAFF-9F2421167E46](https://github.com/user-attachments/assets/9362b629-6209-450b-a36d-425c529c8c5c)
![original-54DC60D1-10CE-4C5F-8894-F8068E87F671](https://github.com/user-attachments/assets/6fc9923a-f15d-4207-9df5-52e641d6c44e)