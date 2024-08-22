# Dealer CRM Application
## Database Schema Design


![Screenshot 2024-08-21 at 6 10 31 PM](https://github.com/user-attachments/assets/575fce59-1bbc-4dc0-bedc-b8ac5b5daaea)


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
        "email": "john.smith@gmail.com",
        "username": "johnsmith",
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
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "password",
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
      }
    }
    ```

## ACCOUNTS

### Get all Accounts

Returns all the accounts.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/accounts
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Accounts": [
        {
          "id": 1,
          "ownerId": 1,
          "companyName": "ABC Construction",
          "equipmentType": ["Dumps", "Flatbeds"],
          "businessType": "Construction",
          "fleetSize": 3,
          "LookingFor": "Dumps",
          "phone": "555-555-5555",
          "address": "123 Some St",
          "city": "Big City",
          "state": CA,
          "zipcode": 94555,
          "notes": Owner loves to go fishing.   
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Get all Accounts owned by the Current User

Returns all the accounts owned (created) by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/account/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Accounts": [
        {
          "id": 1,
          "ownerId": 1,
          "companyName": "ABC Construction",
          "equipmentType": ["Dumps", "Flatbeds"],
          "businessType": "Construction",
          "fleetSize": 3,
          "LookingFor": "Dumps",
          "phone": "555-555-5555",
          "address": "123 Some St",
          "city": "Big City",
          "state": CA,
          "zipcode": 94555,
          "notes": Owner loves to go fishing.   
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Get details of an Account from an id

Returns the details of an album specified by its id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/accounts/:accountId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
          "id": 1,
          "ownerId": 1,
          "companyName": "ABC Construction",
          "equipmentType": ["Dumps", "Flatbeds"],
          "businessType": "Construction",
          "fleetSize": 3,
          "LookingFor": "Dumps",
          "phone": "555-555-5555",
          "address": "123 Some St",
          "city": "Big City",
          "state": CA,
          "zipcode": 94555,
          "notes": Owner loves to go fishing.   
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "Contacts": [
           {
            "id": 1,
            "accountId": 1,
            "name": "Bob Guy",
            "positon": "Operations Manager",
            "phone": "555-555-5555",
            "email": "bguy@io.com"
            }
           ],
           "Actions": [
            {
             "id": 1,
             "accountId": 1,
             "report": "Spoke with Guy about his truck needs. Looking for a used dump truck under $60k",
             "reportDay": 8/20/2024
             }
           ],
           "Orders": [
              {
             "id": 1,
             "accountId": 1,
             "vin": "1XTV333LL607678",
             "model": "International MV",
             "year": 2020,
             "condition": Used,
             "price": 66,700.00,
             "tax": 9.75,
             "license": 1600.00,
             "bodies": 22,000.50,
             "extras": 3,500.00,
             "notes": "1 used International.  Added dump body.  Installed visor and cb radio."
              }
           ],
             "Manager": {
             "id": 1,
             "email": "johnny@sales.com",
             "username": "Johnny",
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

### Create an Account

Creates and returns a new account.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/accounts
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
       "id": 1,
          "ownerId": 1,
          "companyName": "ABC Construction",
          "equipmentType": ["Dumps", "Flatbeds"],
          "businessType": "Construction",
          "fleetSize": 3,
          "LookingFor": "Dumps",
          "phone": "555-555-5555",
          "address": "123 Some St",
          "city": "Big City",
          "state": CA,
          "zipcode": 94555,
          "notes": Owner loves to go fishing.  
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
          "ownerId": 1,
          "companyName": "ABC Construction",
          "equipmentType": ["Dumps", "Flatbeds"],
          "businessType": "Construction",
          "fleetSize": 3,
          "LookingFor": "Dumps",
          "phone": "555-555-5555",
          "address": "123 Some St",
          "city": "Big City",
          "state": CA,
          "zipcode": 94555,
          "notes": Owner loves to go fishing.  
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
          "companyName": "Company Name Required",
          "equipmentType": "EquipmentType Required",
          "businessType": "BusinessType Required",
          "fleetSize": "FleetSize Required",
          "phone": "Phone Number Required",
          "address": "Address Required",
          "city": "City Required",
          "state": "State Required",
          "zipcode": "Zipcode Required",
      }
    }
    ```

### Edit an Account

Updates and returns an existing account.

- Require Authentication: true
- Require proper authorization: album must belong to the current user
- Request

  - Method: PUT
  - URL: /api/accounts/:accountId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
          "companyName": "ABC Construction",
          "equipmentType": ["Dumps", "Flatbeds"],
          "businessType": "Construction",
          "fleetSize": 3,
          "LookingFor": "Dumps",
          "phone": "555-555-5555",
          "address": "123 Some St",
          "city": "Big City",
          "state": CA,
          "zipcode": 94555,
          "notes": "Owner loves to go fishing".
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
       "companyName": "ABC Construction",
          "equipmentType": ["Dumps", "Flatbeds"],
          "businessType": "Construction",
          "fleetSize": 3,
          "LookingFor": "Dumps",
          "phone": "555-555-5555",
          "address": "123 Some St",
          "city": "Big City",
          "state": CA,
          "zipcode": 94555,
          "notes": "Owner loves to go fishing".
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
       "companyName": "Company Name Required",
          "equipmentType": "EquipmentType Required",
          "businessType": "BusinessType Required",
          "fleetSize": "FleetSize Required",
          "phone": "Phone Number Required",
          "address": "Address Required",
          "city": "City Required",
          "state": "State Required",
          "zipcode": "Zipcode Required",
      }
    }
    ```

- Error response: Couldn't find a accoount with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "account couldn't be found"
    }
    ```

### Delete an Account

Deletes an existing album.

- Require Authentication: true
- Require proper authorization: album must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/accounts/:accountId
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

- Error response: Couldn't find a account with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "account couldn't be found"
    }
    ```


## ORDERS

### Get all Orders

Returns all the orders.

- Require Authentication: True
- Request

  - Method: GET
  - URL: /api/orders
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Orders": [
         {
             "id": 1,
             "accountId": 1,
             "vin": "1XTV333LL607678",
             "model": "International MV",
             "year": 2020,
             "condition": Used,
             "price": 66,700.00,
             "tax": 9.75,
             "license": 1600.00,
             "bodies": 22,000.50,
             "extras": 3,500.00,
             "notes": "1 used International.  Added dump body.  Installed visor and cb radio."
        }
      ]
    }
    ```

### Create a Order

Creates and returns a new order for an account.

- Require Authentication: true
- Require proper authorization: album must belong to the current user

- Request

  - Method: POST
  - URL: /api/accounts/:accountId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
             "vin": "1XTV333LL607678",
             "model": "International MV",
             "year": 2020,
             "condition": Used,
             "price": 66,700.00,
             "tax": 9.75,
             "license": 1600.00,
             "bodies": 22,000.50,
             "extras": 3,500.00,
             "notes": "1 used International.  Added dump body.  Installed visor and cb radio."     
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
             "accountId": 1,
             "vin": "1XTV333LL607678",
             "model": "International MV",
             "year": 2020,
             "condition": Used,
             "price": 66,700.00,
             "tax": 9.75,
             "license": 1600.00,
             "bodies": 22,000.50,
             "extras": 3,500.00,
             "notes": "1 used International.  Added dump body.  Installed visor and cb radio."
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
             "vin": "VIN Required",
             "model": "Model Required",
             "year": "Year Required",
             "condition": "Condition Required",
             "price": "Price Required",
             "tax": "Tax Required",
             "license": "License Amount Required,
      }
    }
    ```


### Delete a Order

Deletes an existing order.

- Require Authentication: true
- Require proper authorization: order must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/orders/:orderID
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

- Error response: Couldn't find a order with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "order couldn't be found"
    }
    ```

## ACTIONS

### Get all Actions of the Account Id

Returns all the actions written for the selected Account.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/accounts/:accountId/actions
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Actions": [
        {
          "id": 1,
          "accountId": 1,
          "report": "Called to discuss fleet needs",
          "reportDay": 8/20/2024,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "username": "Johnny",
            "email": "johnny@io.com"
          },
          "Account": {
            "companyName": "ABC Construction",
          "equipmentType": ["Dumps", "Flatbeds"],
          "businessType": "Construction",
          "fleetSize": 3,
          "LookingFor": "Dumps",
          "phone": "555-555-5555",
          "address": "123 Some St",
          "city": "Big City",
          "state": CA,
          "zipcode": 94555,
          "notes": "Owner loves to go fishing".
          }
        }
      ]
    }
    ```


- Error response: Couldn't find a account with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "account couldn't be found"
    }
    ```

### Create a Action for a account based on the account's id

Create and return a new action for a account specified by id.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/accounts/:accountId/actions
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "report": "Spoke with manager today",
      "reportDay": 8/20/2024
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
      "accountId": 1,
      "report": "Spoke with manager today",
      "reportDay": 8/20/2024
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
        "report": "Report text is required",
        "reportDate": "Enter a valid date"
      }
    }
    ```

- Error response: Couldn't find a account with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "account couldn't be found"
    }
    ```

### Edit a Action

Update and return an existing action.

- Require Authentication: true
- Require proper authorization: Action must belong to the current user
- Request

  - Method: PUT
  - URL: /api/actions/:actionId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "report": "Spoke with Operations Manager",
      "reportDate": 9/20/2024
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
      "accountId": 1,
      "report": "Spoke with Operations Manager",
      "reportDate": 9/20/2024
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
       "report": "Report Required",
      "reportDate": "Date Required"
      }
    }
    ```

- Error response: Couldn't find a Action with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Action couldn't be found"
    }
    ```

### Delete a Action

Delete an existing action.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/actions/:actionId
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

- Error response: Couldn't find a Action with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Action couldn't be found"
    }
    ```

## CONTACTS

### Get all of the Users Contacts

Return all the contacts that the current user has.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/current/contacts
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Contacts": [
        {
          "Account": {
            "companyName": "ABC Construction",
            "Contacts": [
               {
            "name": "Nick Scrugg",
             "position": "Manager",
             "phone": 555-555-5555,
             "email": "nick@io.com"
            },
             {
             "name": "Mark Wiseman",
              "position": "CEO",
              "phone": 555-555-5555,
              "email": "mark@io.com" 
             }
            ]
          },
           {
          "Account": {
            "companyName": "On Time Transport",
            "Contacts": [
               {
            "name": "Billy Bob",
             "position": "Manager",
             "phone": 555-555-5555,
             "email": "billy@io.com"
            },
             {
             "name": "Dan Wessen",
              "position": "CEO",
              "phone": 555-555-5555,
              "email": "dan@io.com" 
             }
            ]
          },
        ]
    }
    ```

### Get all Contacts for a account based on the account's id

Return all the purchases for a album specified by id.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/accounts/:accountId/contacts
  - Body: none

- Successful Response: If you ARE the owner of the account.

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Contacts": [
        {
          "Account": {
            "companyName": "ABC Construction",
            "Contacts": [
               {
            "name": "Nick Scrugg",
             "position": "Manager",
             "phone": 555-555-5555,
             "email": "nick@io.com"
            },
             {
             "name": "Mark Wiseman",
              "position": "CEO",
              "phone": 555-555-5555,
              "email": "mark@io.com" 
             }
            ]
          },
        ]
    }
    ```

- Error response: Couldn't find a account with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "account couldn't be found"
    }
    ```

### Create a Contact from a account based on the account's id

Create and return a new contact from a account specified by id.

- Require Authentication: true
- Require proper authorization: account must belong to the current user
- Request

  - Method: POST
  - URL: /api/accounts/:accountId/contacts
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "name": "Billy Bod",
      "position": "Manager",
      "phone": 555-555-5555,
      "email": "billy@io.com"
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
      "accountId": 1,
      "name": "Billy Bod",
      "position": "Manager",
      "phone": 555-555-5555,
      "email": "billy@io.com",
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
        "name": "Name Required",
      "position": "Position Required",
      "phone": "Phone Number RequiredZ",
      "email": "Email Required"
      }
    }
    ```

- Error response: Couldn't find a account with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "account couldn't be found"
    }
    ```
