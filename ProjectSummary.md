# Project Summary

GiftWise streamlines gift-giving for special events, ensuring that everyone gets the perfect gift. Users share wish lists, collaborate on buying gifts, and receive AI-generated gift suggestions. Each user creates a profile associated with their email address. They can populate the profile with their likes, dislikes, and demographic information (including age, gender, etc.) to get accurate AI gift suggestions. Each user also has a Wish List containing all of the items they'd like to receive as gifts, which they may add to or edit at any time.

The main workflow of a user is illustrated in the lo-fi drawings below (see "Example use case"). To coordinate gift-giving with a group of their friends/family, a user first creates an Event (ex. "Christmas 2025"). The user then becomes the host of the Event. Each Event can be public or private. Public Events are visible to any other user and may be joined by anyone, while private Events are only visible/joinable by users that the host invites. Hosts can invite other users to join any Event (Public or Private) and may remove users from the Event. Once a user accepts the invite to join an Event, the user selects the items from their Wish List that they want others in the Event to view (and potentially gift to them). The user can also set their own personal budget for the Event. The user's personal budget is the maximum amount of money that the user wants to spend on gifts for that Event.

From the Event's main page, users can view the other users that have joined the Event. They can message any other user in a general Event chat. If they select the name of another user, they can view a list of the gifts that the user wants. They can also see if someone has "claimed" an item on the user's gift list. Claiming a gift means that a user is signaling to others that they're planning on getting that gift for that user, and only one user can claim a single gift. Once the user who claimed the gift has actually gone out and bought it, the user marks that the gift has been purchased. If another user views that particular person's gift list, they will see that that gift has already been purchased. After a user claims a gift, the user's budget updates. If the user tries to go over budget, they will get a notification alerting them to the budget constraint. When choosing gifts for their family/friends, users are not limited to the gifts that are on their loved ones' wish lists. The user can use an LLM to generate gift suggestions or can type in their own gift idea, which is then added to the recipient's list. Additionally, the user can save LLM-generated gift ideas for that person so they can decide what to get them later on.

## Questions for Customers:
* Should the names of the gift givers be anonymous? For example, instead of letting every user know that Tatum has purchased a gift for Mom, should we just show that "someone purchased this gift already?"
* For the Event chat, do you want a user to be able to message all other users at the same time, or should the user only be able to talk to one other person at a time (or do you want both capabilities)?
* Is our idea of handling public versus private events in line with your vision? If not, what would you like changed?
* Any opinions on the lo-fi sketches are appreciated.

## Example use case: Christmastime
<img width="652" height="810" alt="image" src="https://github.com/user-attachments/assets/a62f6b28-a453-4c97-9de1-4258182638e4" />
<img width="693" height="755" alt="image" src="https://github.com/user-attachments/assets/c22d016c-30af-471e-9de4-d77cbf4b2eb0" />


***

Notes (Team use):
* User sets up a profile associated with their email address
* User adds items they want to receive to their Wish List
* Users create Events that other Users can join (ex. "Christmas 2025")
* Users can "friend" other Users and view their friends list
* Users can invite their friends to an Event
* Once a User accepts an invitation to join and Event, they can select the items from their Wish List that they want others in that Event to get for them
  * Users can also set a personal budget for themselves for the Event. This is the maximum amount of the money they want to spend on gifts for the other Users in that Event.
* User can view the other Users in the Event. They can select another User and view what gifts other people are planning to get them/already got them. The User can then select an available gift from that person's Wish List (or input their own gift) and "claim" it. Claiming a gift means that they're signaling to other users that they're planning to get that gift for that person, and only one User can claim a single gift. Once the User has actually gone out and purchased the gift, they'll mark that the gift has been purchased. Their budget will update with the gift's cost.
* A User can generate gift ideas for a person with an LLM that will use that person's Wish List and profile info to suggest gifts.