## Features Completed
* Create account
* Log in
* Log out
* Create new events
* View all events the user created
* Modify an event the user created
* Delete events the user created
* Publish a wish list consisting of gifts the user wants to receive
* Update profile info, including personal details and a bio

## Features Not Completed
* Add another user to friends list
* Delete another user from friends list
* A user can set their own personl budget for an event
* Reset password
* Join event as a participant
* select items from their wish list that a user wants others to see for a certain event

## Issues and Steps to Mitigate
1. Heroku deployment issues
> We were able to deploy our initial codebase, but after merging changes from different team members, the deployment failed. This was because we did not have a discussion as a team in the beginning of the project about how we were all going to configure our app for deployment. Some team members used Kamal, while others did not. Ultimately, we realized that the way that Kamal was set up made it incompatible with Heroku. To resolve this, we had to completely change our app's structure to successfully deploy, which prevented us from working on other user stories. This issue could have been avoided if we agreed as a team beforehand on the structure of our app. This also could have been avoided by deploying earlier. Next sprint, we plan on fully fixing the structure of the code this upcoming weekend so that it matches what each team member agrees upon. We will also deploy before we start working on any additional features.

2. .gitignore
> Some team members included .idea files and coverage/ folders in their PRs. When other group members tried to merge their changes to their local branches, their code would not work anymore. We solved this issue by agreeing as a team on what to include in our .gitignore files (.idea files and coverage/ folders, at a minimum). This issue could have been avoided by having this discussion earlier to make sure everyone has the same .gitignore. Next sprint, we will verify that the .gitignore is properly located and configured in everyone's local repos. We will also set up automated checks during the PR process to make sure that each merge request fits our standards.

## Database Diagram
<img width="1756" height="1538" alt="image (1)" src="https://github.com/user-attachments/assets/2ebde1cc-174b-4944-b421-8322badb8494" />

## UI/Storyboard Sketches
<img width="652" height="810" alt="image" src="https://github.com/user-attachments/assets/a62f6b28-a453-4c97-9de1-4258182638e4" />
<img width="693" height="755" alt="image" src="https://github.com/user-attachments/assets/c22d016c-30af-471e-9de4-d77cbf4b2eb0" />


