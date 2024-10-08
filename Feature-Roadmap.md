# Need to complete before release

- Add UCC email settings
- Rework email templates
- Set up tasks for emailing receipts
- Deploy to unigames.ucc.asn.au
- Set up Lich on new deployment
- Change bot linking to new deployment url

# Completed Features

* Entire Website Redesign
  * Light / Dark Mode
  * Updated some of the static pages
  * Constitution updated
  * Support for new themes in future
* Library Enhancements
  * Revamped the Library Dashboard
  * Reworked the old "external borrowing forms" into "Reservations".
    * New Reservation system allows for both Internal (Unigames Members) and External Reservations.
    * Returning items borrowed via a reservation is now done through the regular workflow for returning items.
  * Added an advanced, syntax-based search for library items.
    * Note: This search is not currently fully featured, and possibly contains bugs. See the "known issues" section below.
  * Reworked the Member / User system
    * Instead of a first-name, last-name, and preferred name, Unigames now tracks a "short name", and "long name" for each member.
      * By default, each member's "short name" is equal to their preferred name in the old system.
      * By default, each member's "long name" is equal to their preferred name + their last name in the old system.
      * This may lead to some names being incorrect. Details can be corrected when you renew your Unigames membership, or can be manually corrected by Committee upon request.
    * All members now have an account (not just Gatekeepers / Committee). 
      * To access your account, you will have to submit a "forgot password" request, using the email address you used to sign up to the club with.
    * Regular members now have access to the following features:
      * Submit a request to reserve Library items.
      * See details of all library items that they have borrowed, including the due date.
      * Update their email address
      * More easily update their email mailing list preferences
      * Ability to link their Discord account, for future features and integration with the Unigames Discord Bot and Server.

## Current Known Issues

* Some member names may be incorrect as a result of the backend change to what names are stored.
  * Names can be updated when your membership is renewed, or Committee can correct them manually upon request.
* Library Search
  * Library text search is currently not "fuzzy" (i.e. it will not tolerate any misspellings.)
  * Due to the complicated nature of the syntax-search feature, there are probably bugs that I haven't found. Please report all bugs to the #tech-support channel in the Discord.
  * There is currently no syntax guide for the advanced search options. This will be added soon.
  * There is currently no library advanced search form / dialog. This will be added soon.
* Some elements may not respect light / dark mode, and some visual glitches may occur.

Any issues discovered can be reported to the #tech-support channel in the Discord.

## Upcoming Features
Note: Features listed here are subject to change, and are not necessarily listed in order of priority.

- Library search syntax guide and advanced search dialog.
- A borrowing strikes system for the Library.
- A way for the Librarian to better control when items are borrowable (e.g. to restrict borrowing before a Camp)
- Website x Discord Bot Integrations
  - Posting news / minutes in the Discord
  - Members can opt in to Discord message reminders about library items
- A way to determine if the clubroom is open
- A way to send messages to the clubroom (e.g. to request to be let in to Cameron Hall.)
- Committee Gatcha
