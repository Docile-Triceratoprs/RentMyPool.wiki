Welcome to the RentMyPool wiki!

1. Create User Authentication.
  - Create login page
    - login page should have an option to sign in as a renter or lister
    - should redirect you to renter or lister profile page when authentication is completed
  - Create signup page
  - Create user sessions
  - Hash/Salt passwords
  - Create user/password schema in mongo

2. Create payment methods
  - page for payments info (Maybe does a lot of this for you)
  - add to this page as stripe is researched 
  - integrate stripe

3. Save images in DB.
  - augment list page to upload an image.
  - have that image be saved in the DB.
  - have the image appear in rent page.

4. Functionality and Design of rent page.
  - first takes you to a page that asks your location and data you want to rent.
  - then takes you to available options page. 
    - have google maps on the page showing you and all the pools around you. 
    - have list of pools shown on map to appear beside map.
    - be able to filter list of pools on rent page.
       - be able to filter by price, location, user.
  - selection of a pool brings you to new Confirmation Page.

5. Functionality and Design of List page.
  - Have following input fields post to database; 
     - Username, price/hour, location, image, pool-size(min max depth)

6. Create calendar
  - reserve a pool for a given data. 
  - check availability for dates.
  - just block out entire days. 

7. Design Confirmation Page.
  - blocks out day on calendar.
  - stripe payment.
  - on page there is a picture of the pool and all relevant info about pool. 

8. Listers profile page.
  - Can edit his information(Change password, username, location, price etc...).
  - Able to view payment history. 
  - See calendar of when his pool is reserved.

9. Renters profile page.
  - All the same info editablity 
  - Able to view when he rented and what he rented.

10. Refactor to flux on the front end.

11. Augment nav bar on landing page to include Login, Signup page buttons.

12. Documentation
  - write comments throughout code to explain what everything is doing and how it works.
  - write doc pages and README's

13. Tests
  - create tests to make sure everything works. 
