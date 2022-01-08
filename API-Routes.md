This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## **spots**
- Logged in users can host a new spot, update the spot, and delete the spot.
  - `POST /api/spots`
  - `DELETE /api/spots/:id`
  - `PUT /api/spots/:id`

## **reviews**
- Logged in users can post a new review and update the review.
  - `POST /api/reviews`
  - `DELETE /api/reviews/:id`

## **bookings**
- Logged in users can make a booking and update the booking, and delete the booking.
  - `POST /api/bookings`
  - `DELETE /api/bookings/:id`
  - `PUT /api/bookings/:id`