# User facing routes

## /login

**Log in page**
This page displays a log in form

   * GET /login

   * POST /login

## **/signup**

**Sign up Page**
This page displays a signup form.

  * GET /signup

  * POST /signup

## **/**
**For Logged In Users:**
This page display current spots, as well as navigation bar, button to add a spot, dropdown menu logout. Logged in user can like spots. As a host, can add a spot.

**For Logged Out Users:**
This page display current spots, as well as navigation bar, button to add a spot, dropdown menu to login, signup.

## **/spots**
This page displays spots, as well as navigation bar. Logged in users can add a spot here.
  - POST /spots
  - GET /spots

## **/spots/:id**
This page displays a specific spot that created. On this page, logged in user can like, leave a review, and a link to the host's profile. The user who created the spots can edit and delete the spot on this page. Under /spots/:id, one user can book a cabin.
  - GET /spots/:id
  - POST /spots/:id

## **/users/:id/bookings/:id/review**
This page is to add a new review for those has stayed at the cabin but hasn't left a review yet. 
  - POST /users/:id/bookings/:id/review

## **/users/:id**
This page display one user's created spots. If
  - GET /users/:id



