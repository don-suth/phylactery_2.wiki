# Apps
Most of the folders inside the `phylactery_2` directory are "apps", which each handle specific functions related to the website.

## Accounts
- Ties in to the authentication system, and handles the User Accounts (which is different from the Member records.)
- It also handles the emails of each member, and linking their accounts to Discord.
- This shouldn't need to be touched unless you are messing with any of the above systems.

## Blog
- Handles the news posts on the website, which is currently mostly used for the Minutes.
- Also handles emailing out notifications about these posts to specific "mailing lists".

## Control Panel
- Used specifically by members with higher privileges (Gatekeepers, Webkeepers, Committee) to perform specific functions.
- The implementation of this system is a bit complicated. Until a more detailed post is made, it is highly recommended you speak with Donald before messing with this.

## Door
- Supports a view that shows the current status of the Door, and a form that allows Gatekeepers to open/close the door.
- It also logs the door being opened or closed, either by this website or the Discord bot, in the database.

## Library
- One of the big ones.
- Stores:
  - Library Items
  - Tags for the Library Items
  - Borrowing Records
  - Reservations
  - Library Strikes (in the future)
- Handles:
  - Borrowing / Returning Library Items
  - Reservation management
  - Due Date reminder emails
  - Library Dashboard

## Members
- Another one of the big ones.
- Stores:
  - Membership info for all members
  - Ranks for members (tracks members that are Gatekeepers, Committee, etc.)
  - 

