## Features Completed

* Clone event
* View history of events
* Search event
* Set personal event budget
* Budget auto-updates with purchased gifts
* View history of gifts for each friend
* Gift Assistant remembers what gifts you've given that person before
* Notify users by email if their event date is coming up
* Save gift suggestions from the Gift Assistant page

## Features Not Completed
* We completed all planned features in this sprint.

## Issues and Steps to Mitigate
* This sprint, we decided to make separate models for gift ideas that users suggest for others (Suggestions) and gift ideas that users request themselves (Preferences). Originally, we handled both of these items using the same model (Preferences). However, this resulted in the creation of many similar but repetitive functions in the Preferences controller. To DRY out our code, we had to create the Suggestions model in Sprint 3. While this change was necessary to clean up our business logic, it did not create new functionality for the user. It would've been more efficient to spend more time discussing the differences between wishlist items and user-created gifts before implementation. Having more group discussions in the future about the use cases of the app and the database logic behind them would make it so we could spend more time adding new features for users.
* Sometimes, we implemented UI design choices without agreeing upon a common layout as a team. This led to the creation of multiple layout option branches and many hours wasted programming undesired designs. In the future, it would be better to spend more time agreeing on a desired layout before implementation.

## Database Diagram
<img width="952" height="873" alt="image" src="https://github.com/user-attachments/assets/b471aaf8-18ce-4577-8ae8-ff4576376431" />

## Sketches for stories in this sprint:
![Image (7)](https://github.com/user-attachments/assets/8eacf094-2d97-496d-aaee-64eeb7ad9503)