 # Restaurant Schema
---
## Visit
| id | user | srch_id | r_id | rating |
| -- |:----:|:-------:|:------:|:------:|
| 1 | rob   | 1 | 1 | Selected |
| 2 | rob   | 4 | 6 | Like | 
| 3 | dj    | 3 | 3 | Love |
| 4 | rob   | 5 | 4 | Undecided | 
| 5 | dj    | 3 | 5 | Love | 
| 6 | dj    | 3 | 6 | Undecided |
| 7 | dj    | 4 | 7 | Like | 

## Restaurant
| id | name   | loc_id | price |
| -  |:---------:|:---:|:---:
| 1  | dominos   | 3   | $ |
| 2  | chipotle  | 4   | $ |
| 3  | blackbird | 1   | $ |
| 4  | pizzarama | 3   | $ | 
| 5  | triangle  | 1   | $\$ | 
| 6  | chipotle  | 2   | $ | 
| 7  | new place | 1   | $\$ |


## Search
| id | user | terms | loc |
| -  |:-----:|:----:|:---:| 
| 1  | rob | pizza  | 3 |
| 2  | ryan | pizza | 1 |
| 3  | dj | vegan   | 1 |
| 4  | dj | mexican | 2 |
| 5  | rob | pizza  | 4 |

## Location
| id | city | zip |
| -  |:----:|:---:|
| 1  | philly| |
| 2  | pittsburgh | |
| 3  | cranberry | |
| 4  |  | 15090 |


# Flow(s) 
---

## Standard Flow
- Check to see if they have selected a restaurant
  - if yes 
    - show in card that they picked
- User comes to page enters in terms and city/zip
  - check if location exists?
  - insert location/zip into Location table
    - return id
  - check if search exists?
  - create search 
    - insert user terms location into SEARCH
    - return id
- Retrieve restaurants 
- Display to user
    - includes: name, location, price, and info 
    - Has options:
      - Go Here
      - Maybe Later
      - No way
- User selects restaurant(s)
  - tiles go away with selection other than "Go Here"
    - Store selections somehow
  - update Restaurants table with restaurants user updated rating(s) 
    - Go Here -> **Selcted** 
    - Maybe Later -> **Undecided** 
      - *if applicable*
    - No Way -> **Hated** 
      - *if applicable*
- User Returns to site and is prompted for rating
  - Update Visit table 
    - Restaurant with **Selected** rating