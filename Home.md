Welcome to the decidingFactor wiki!

## What it does Now
- Has simple homepage
- Has ability to sign in
- Ability to sign up
- Logic to retrieve restaurants from Yelp
    - Ability to display them on a page
- DB layout for the project

## What it needs
### User interaction with site
- Reset password with Email
- Page to enter in search terms, location, search name
    - If going off existing search, have ability to pick restaurant randomly or one from existing places you have been and liked (Only after certain number have been added)
- Modal to pop up with restaurant when picked
    - Shows Yelp Review and allows user to Pass, Select, or Say you have already been there (maybe).
    - If been there can say whether you liked it or not
### Backend
- Logic to randomly pick restaurant 
    - Needs to handle offset (Yelp only returns certain number) 
    - Get total divide by amount results returned to get offset number
    - Keep track of offset number and randomly pick number to get offset (DB)
- Logic to pick based off places you have been
    - Factor in liked and loved, exclude dislike
## Where this is going
- Add other things that can be decided other than restaurants
- Add feature to decide between places that you might already know you want to go
- Show places you frequent and have dashboard to show you other information
- Open to other ideas to incorporate