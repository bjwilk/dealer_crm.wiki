# Dealer CRM Application
## Database Schema Design

![Screenshot 2024-08-21 at 5 57 33 PM](https://github.com/user-attachments/assets/aeecca3c-9ff0-47e2-8ccf-7081ee70a371)
!(https://dbdiagram.io/d/crm-app-65dbf4105cd0412774c7b0a5)

## API Documentation

## USER AUTHENTICATION/ AUTHORIZATION

### All endpoints that require authentication



All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/session
  - Body: none

- Successful Response when there is a logged in user

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "johnsmith",
        "bio": "",
        "website": "",
        "spotify": "",
        "instagram": "",
        "facebook": "",
        "profileImageUrl": "",
        "bannerImageUrl": "",
        "backgroundImageUrl": "",
        "createdAt": "2021-11-19 20:39:36", _may not need timestamps_
        "updatedAt": "2021-11-19 20:39:36"
      }
    }
    ```

- Successful Response when there is no logged in user

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/session
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request", // (or "Validation error")
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "password",
      "bio": "",
      "website": "",
      "spotify": "",
      "instagram": "",
      "facebook": "",
      "profileImageUrl": "",
      "bannerImageUrl": "",
      "backgroundImageUrl": ""
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request", // (or "Validation error")
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## ALBUMS

### Get all Albums

Returns all the albums.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/albums
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Albums": [
        {
          "id": 1,
          "userId": 1,
          "title": "The Dark Side of the Moon",
          "type": "Digital",
          "coverImageUrl": "www.image.com",
          "description": "The Dark Side of the Moon is the eighth studio album by the English rock band Pink Floyd",
          "producer": "Capitol Records",
          "tags": ["Stoner Rock", "Classic Rock"],
          "price": 9.99,
          "stock": 123,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Get all Albums owned by the Current User

Returns all the albums owned (created) by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/albums/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Albums": [
        {
          "id": 1,
          "userId": 1,
          "title": "The Dark Side of the Moon",
          "type": "Digital",
          "coverImageUrl": "www.image.com",
          "description": "The Dark Side of the Moon is the eighth studio album by the English rock band Pink Floyd",
          "producer": "Capitol Records",
          "tags": ["Stoner Rock", "Classic Rock"],
          "price": 9.99,
          "stock": 123,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### Get details of an Album from an id

Returns the details of an album specified by its id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/albums/:albumId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "title": "The Dark Side of the Moon",
      "type": "Digital",
      "coverImageUrl": "www.image.com",
      "description": "The Dark Side of the Moon is the eighth studio album by the English rock band Pink Floyd",
      "producer": "Capitol Records",
      "tags": ["Stoner Rock", "Classic Rock"],
      "price": 9.99,
      "stock": 123,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "numReviews": 5,
      "avgRating": 4.5,
      "Tracks": [
        {
          "id": 1,
          "name": "Fragments of time",
          "duration": 239
        },
        {
          "id": 2,
          "name": "Again",
          "duration": 252
        },
        {
          "id": 3,
          "name": "Out of context",
          "duration": 109
        },
      ],
      "Purchases": [
        {
          "id": 1,
          "userId": 2,
          "quantity": 1
        },
        {
          "id": 2,
          "userId": 3,
          "quantity": 1
        }
      ],
      "Artist": {
        "id": 1,
        "userName": "Failsafe",
        "profileImageUrl": "images/profiles/profile.png"
      }
    }
    ```

- Error response: Couldn't find an album with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "album couldn't be found"
    }
    ```

### Create an Album

Creates and returns a new album.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/albums
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "title": "The Dark Side of the Moon",
      "type": "Digital",
      "coverImageUrl": "www.image.com",
      "description": "The Dark Side of the Moon is the eighth studio album by the English rock band Pink Floyd",
      "producer": "Capitol Records",
      "tags": ["Stoner Rock", "Classic Rock"],
      "price": 9.99,
      "stock": 123,
      "type": "CD"
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "title": "The Dark Side of the Moon",
      "type": "Digital",
      "coverImageUrl": "www.image.com",
      "description": "The Dark Side of the Moon is the eighth studio album by the English rock band Pink Floyd",
      "producer": "Capitol Records",
      "tags": ["Stoner Rock", "Classic Rock"],
      "price": 9.99,
      "stock": 123,
      "type": "CD",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request", // (or "Validation error")
      "errors": {
        "title": "Title Required",
        "coverImageUrl": "Cover Image Required",
        "description": "Description Required",
        "producer": "Producer Required",
        "tags": "Genre Required",
        "price": "Price Required",
        "stock": "Stock Required",
        "type": "Type Required"
      }
    }
    ```

### Edit an Album

Updates and returns an existing album.

- Require Authentication: true
- Require proper authorization: album must belong to the current user
- Request

  - Method: PUT
  - URL: /api/albums/:albumId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "title": "The Dark Side of the Moon",
      "type": "Digital",
      "coverImageUrl": "www.image.com",
      "description": "The Dark Side of the Moon is the eighth studio album by the English rock band Pink Floyd",
      "producer": "Capitol Records",
      "tags": ["Stoner Rock", "Classic Rock"],
      "price": 9.99,
      "stock": 123,
      "type": "CD"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "title": "The Dark Side of the Moon",         
      "type": "Digital",
      "coverImageUrl": "www.image.com",
      "description": "The Dark Side of the Moon is the eighth studio album by the English rock band Pink Floyd",
      "producer": "Capitol Records",
      "tags": ["Stoner Rock", "Classic Rock"],
      "price": 9.99,
      "stock": 123,
      "type": "CD",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request", //(or "Validation error")
      "errors": {
        "title": "Title Required",
        "type": "Digital",
        "coverImageUrl": "Cover image Required",
        "description": "Description Required",
        "producer": "Producer Required",
        "tags": "Genre Required",
        "price": "Price Required",
        "stock": "Stock Required",
        "type": "Type Required"
      }
    }
    ```

- Error response: Couldn't find a album with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "album couldn't be found"
    }
    ```

### Delete an Album

Deletes an existing album.

- Require Authentication: true
- Require proper authorization: album must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/albums/:albumId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error response: Couldn't find a album with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "album couldn't be found"
    }
    ```


## TRACKS

### Get all Tracks

Returns all the tracks.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/tracks
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Tracks": [
        {
          "id": 1,
          "name": "House of Self Undoing",
          "albumId": 14,
          "name": "House of Self Undoing",
          "file": ""musicfiles/tracks/track1.mp3",
          "duration": 180,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Create a Track

Creates and returns a new track for an album.

- Require Authentication: true
- Require proper authorization: album must belong to the current user

- Request

  - Method: POST
  - URL: /api/albums/:albumId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "name": "Fragments of time",
      "file": "musicfiles/tracks/track1.mp3",
      "duration": 203      
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "albumId": 1,
      "name": "Fragments of Time",
      "file": "musicfiles/tracks/track1.mp3",
      "duration": 203,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request", // (or "Validation error")
      "errors": {
        "name": "Track Name Required",
        "file": "Music File Required",
        "duration": "Track Duration Required,
      }
    }
    ```


### Delete a Track

Deletes an existing track.

- Require Authentication: true
- Require proper authorization: track must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/tracks/:trackId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error response: Couldn't find a track with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "track couldn't be found"
    }
    ```

## REVIEWS

### Get all Reviews of the Current User

Returns all the reviews written by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/reviews/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "albumId": 1,
          "review": "This was an awesome album!",
          "stars": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
          "album": {
            "title": "The Dark Side of the Moon",
            "productTypeId": 1,
            "coverImageUrl": "www.image.com",
            "description": "The Dark Side of the Moon is the eighth studio album by the English rock band Pink Floyd",
            "producer": "Capitol Records",
            "tags": ["Stoner Rock", "Classic Rock"],
            "price": 9.99,
            "stock": 123,
            "type": "CD"
          }
        }
      ]
    }
    ```

### Get all Reviews by a album's id

Returns all the reviews that belong to a album specified by id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/spots/:spotId/reviews
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "albumId": 1,
          "review": "This was an awesome album!",
          "stars": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          }
        }
      ]
    }
    ```

- Error response: Couldn't find a album with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "album couldn't be found"
    }
    ```

### Create a Review for a album based on the album's id

Create and return a new review for a album specified by id.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/albums/:albumId/reviews
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "review": "This was an awesome album!",
      "stars": 5
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "albumId": 1,
      "review": "This was an awesome album!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "review": "Review text is required",
        "stars": "Stars must be an integer from 1 to 5"
      }
    }
    ```

- Error response: Couldn't find a album with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "album couldn't be found"
    }
    ```

- Error response: Review from the current user already exists for the album

  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already has a review for this album"
    }
    ```

### Edit a Review

Update and return an existing review.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user
- Request

  - Method: PUT
  - URL: /api/reviews/:reviewId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "review": "This was an awesome album!",
      "stars": 5
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "albumId": 1,
      "review": "This was an awesome album!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "review": "Review text is required",
        "stars": "Stars must be an integer from 1 to 5"
      }
    }
    ```

- Error response: Couldn't find a Review with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Review couldn't be found"
    }
    ```

### Delete a Review

Delete an existing review.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/reviews/:reviewId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error response: Couldn't find a Review with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Review couldn't be found"
    }
    ```

## PURCHASES

### Get all of the Current User's purchases

Return all the purchases that the current user has made.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/purchases/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "purchases": [
        {
          "album": {
            "title": "The Dark Side of the Moon",
            "productTypeId": 1,
            "coverImageUrl": "www.image.com",
            "description": "The Dark Side of the Moon is the eighth studio album by the English rock band Pink Floyd",
            "producer": "Capitol Records",
            "tags": ["Stoner Rock", "Classic Rock"],
            "price": 9.99,
            "stock": 123,
            "type": "CD"
          },
          "userId": 2,
          "albumId": 1,
          "quantity": 2,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Get all purchases for a album based on the album's id

Return all the purchases for a album specified by id.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/albums/:albumId/purchases
  - Body: none

- Successful Response: If you ARE NOT the owner of the album.

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "purchases": [
        {
          "albumId": 1,
          "quantity": 420
        }
      ]
    }
    ```

- Successful Response: If you ARE the owner of the album.

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "purchases": [
        {
          "User": {
            "id": 2,
            "firstName": "John",
            "lastName": "Smith"
          },
          "id": 1,
          "albumId": 1,
          "userId": 2,
          "quantity": 2,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

- Error response: Couldn't find a album with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "album couldn't be found"
    }
    ```

### Create a Purchase from a album based on the album's id

Create and return a new purchase from a album specified by id.

- Require Authentication: true
- Require proper authorization: album must NOT belong to the current user
- Request

  - Method: POST
  - URL: /api/albums/:albumId/purchases
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "quantity": 2
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "albumId": 1,
      "userId": 2,
      "quantity": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "quantity": "Must enter quantity"
      }
    }
    ```

- Error response: Couldn't find a album with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "album couldn't be found"
    }
    ```

## WISHLIST

### Get all of the Current User's wishlist items

Return all the wishlist that the current user has made.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/wishlist/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "wishlist": [
        {
          "userId": 2,
          "albumId": 1
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        },
        {
          "userId": 2,
          "albumId": 2
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        },
        {
          "userId": 2,
          "albumId": 3,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Add an Album to Wishlist by Album id

Create and return a new wishlist item specified by album id.

- Require Authentication: true
- Require proper authorization: album must NOT belong to the current user
- Request
  - Method: POST
  - URL: /api/albums/:albumId/wishlist
  - Headers:
    -Content-Type: application/json
  -Body:

    ```json
    {
      "id": 1,
      "albumId": 1,
      "userId": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```
- Successful Response
  - Status Code: 200
  - Headers:
    -Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "albumId": 1,
      "userId": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "Album": {
        "title": "Motion",
        "price": 15,
      },
      "Artist": {
        "username": "Failsafe",
      },
    }


## SHOPPING CART

### Get all of the Current User's shoppingCart

Return all the shoppingCart items that the current user has made.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/shoppingCart
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "ShoppingCart": [
        {
          "id": 1,
          "albumId": 1,
          "userId": 2,
          "quantity": 1,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        },
        {
          "id": 2,
          "albumId": 2,
          "userId": 2,
          "quantity": 1,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Add an Album to ShoppingCart by Album id

Create and return a new item in the shopping cart specified by id.

- Require Authentication: true
- Require proper authorization: album must NOT belong to the current user
- Request

  - Method: POST
  - URL: /api/albums/:albumId/shoppingCart
  - Headers:
    - Content-Type: application/json

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "albumId": 1,
      "userId": 2,
      "quantity": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "Album": {
        "title": "Motion",
        "price": 15,
      },
      "Artist": {
        "username": "Failsafe",
      },
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "quantity": "Must enter quantity"
      }
    }
    ```

- Error response: Couldn't find a album with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "album couldn't be found"
    }
    ```