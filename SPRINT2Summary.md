## Features Completed

* Leave an event
* Delete people from event
* View all people in my event
* Add people to an event
* Join an event as a participant
* Reject event invitation
* Add ability to chat with a Gift Suggestion Assistant
* Select a gift for someone else in an event
  * Right now, you can view a user's wish list within an event. You can select a gift from the wish list to get for them by "claiming" the gift. This indicates to everyone else in the event that you intend to purchase this item for that user. However, if you don't see anything on their wish list that you want to buy, you can add your own gift suggestion to that person's list. The person will not see your gift suggestion as part of their wish list, since they didn't add it themselves.
* Mark a gift idea as "Purchased"
* Give Gift Assistant a Preloaded Context
* Add user facing option to generate gift ideas
* Delete a user from my friends list
* Add a user to my friends list
* Add forget password feature

## Features Not Completed
* Notify the user if an event they're involved in is coming up soon
* Select specific items from their wish list that a user wants others to see in the event (Right now, when a user joins the event, everyone in the event automatically sees everything on their wish list).
* Set a personal budget for an event
* The AI gift assistant can remember past conversations

## Issues and Steps to Mitigate
* This sprint, we implemented a feature that allows users to pick out the gifts they're going to buy for other users in the event. In the previous sprint, we made a "Preferences" model, and each "preference" is an item on a user's wish list. We decided to add a few columns to the Preference table to allow users to select gifts for other users (and to suggest additional gifts for users that users did not put on a wish list themselves). While users can successfully claim gifts and mark them as purchased, we realized at the end of the sprint that it may be more beneficial to create two separate models that differentiate wish list items (Preferences) versus gift ideas that other users suggest for a different user. In Sprint 3, we plan to keep the functionality of the app largely the same while reorganizing our database schema. Having two different models for wish list items and gift suggestions will increase maintainability and allow us to use more resourceful routes. In hindsight, if we had spent more time considering the database design in the beginning of the sprint, we might have come to the realization earlier. Next sprint, to increase our efficiency, we will spend more time as a group discussing database design choices and the possible consequences of each implementation before programming.

## Database Diagram
<img width="2708" height="1628" alt="sprint2-diagram" src="https://github.com/user-attachments/assets/cb40ab84-57c8-43e2-b95f-2680d30e9ee5" />

## Sketches for stories in this sprint:

[Event page.pdf](https://github.com/user-attachments/files/23827971/Event.page.pdf)
<img width="1152" height="648" alt="LowFiGiftAssistant" src="https://github.com/user-attachments/assets/3f556699-145e-4517-a5c1-b1649e930a44" />
[SELT Friends UI sketches.pdf](https://github.com/user-attachments/files/23830010/SELT.Friends.UI.sketches.pdf)

[Claiming Purchasing Gifts Sketches.pdf](https://github.com/user-attachments/files/23830061/Claiming.Purchasing.Gifts.Sketches.pdf)
