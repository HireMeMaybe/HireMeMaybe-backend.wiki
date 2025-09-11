# Authentication
## POST /auth/google/cpsk
Register new CPSK student user or login user that already exist via Google Oauth2 and provided access token
- Request body schema
    ```
    {
        "code":"<string of authorization code provided by google>"
    }
    ```
- Return 200 if
    - Authorization are valid and able to login / register return with user information and access token
    ```
    Response body example: 
    {
        "access_token": "<access token provided by backend>",
        "user": {
            "id": "<user unique id>",
            "User": {
                "ID": <This one is irrevelant don't use it I will get rid of it>,
                "CreatedAt": "<Created time>",
                "UpdatedAt": "<Last updated time>",
                "DeletedAt": "<Delete time>",
                "tel": "<Telephone num>",
                "email": "<User email>",
                "id": "<user unique id>",
                "username": "<User username (This one just for testing sake)>"
            },
            "first_name": "Pasu",
            "last_name": "Sasin",
            "program": "<Could be SKE or CPE only;>",
            "year": null,
            "soft_skill": [
                "Communicate",
                "Sigma"
            ],
            "resume_id": 1,
        }
    }
    ```
- Return 400 if
    - Authorization code not provided
    - Can't validated authorization code

## POST /auth/google/company
Register new Company user or login user that already exist via Google Oauth2 and provided access token
- Request body schema
    ```
    {
        "code":"<string of authorization code provided by google>"
    }
    ```
- Return 200 if
    - Authorization are valid and able to login return with user information and access token
    ```
    Response body example: 
    {
        "acess_token": "<access token provided by backend>",
        "user": {
            "id": "<user unique id>",
            "User": {
                "ID": <This one is irrevelant don't use it I will get rid of it>,
                "CreatedAt": "<Created time>",
                "UpdatedAt": "<Last updated time>",
                "DeletedAt": "<Delete time>",
                "tel": "<Telephone num>",
                "email": "<User email>",
                "id": "<user unique id>",
                "username": "<User username (This one just for testing sake)>"
            },
            "verified_status": "<Unverified, Pending, or Verified only>",
            "name": "Start UP 101",
            "overview": "This company have nothing special yet",
            "industry": "",
            "size": "XXS"
        }
    }
    ```
- Return 201 if
    - Authorization are valid and able to register return with user information and access token
    ```
    Response body is the same with 200 but with
    {
        "verified_status": "Unverified",
        "name": "",
        "overview": "",
        "industry": "",
        "size": ""
    }
    ```
- Return 400 if
    - Authorization code not provided
    - Can't validated authorization code
- Return 500 if
    - Database error
    - Unable to generate access token

## POST /auth/register
Register user locally using username and password
```
Request body example:
{
    "username": "Jesus Christ",
    "password": "Bible3000",
    "role": "cpsk"
}
```
- Return 201 if user is created
    ```
    Response body example
    {
        "access_token": "<Access token>",
        "user": {
            "id": "<User's id>",
            "User": {
                "ID": <ignore this>,
                "CreatedAt": "<Date created>",
                "UpdatedAt": "<Latest update>",
                "DeletedAt": null,
                "tel": null,
                "email": null,
                "id": "<User's id>",
                "username": "Jesus Christ",
                "profile_picture": ""
            },
            "first_name": "",
            "last_name": "",
            "program": null,
            "year": null,
            "soft_skill": null,
            "resume_id": null
        }
    }
    ```
- Return 400 if
    - Username or password is not provided
    - Role is not `cpsk` or `company`
    - Username already exist in the database
    - Password is shorter than 8 characters
   
- Return 500 if
    - Database error occur
    - Password hashing fail
    - Failed to generate access token

## POST /auth/login
Login user locally using username and password with request body as the same with POST /auth/register **BUT without `role` field**
- Return 200 if successfully login user, response body is the same as POST /auth/register 201 response
- Return 400 if username or password is not provided
- Return 401 if username or password is incorrect
- Return 500 if
    - Database error occur
    - Failed to generate access token

# Get Profile
## GET /cpsk/myprofile
Get currently login user profile. This path require user authentication
- Return 200 if
    - Authorization are valid and able to login / register return with user information and access token
        ```
        Response body example: 
        {
            "id": "ccd99d76-2d7b-4e0c-80e1-fbecfa5e8886",
            "User": {
                "ID": 0,
                "CreatedAt": "2025-08-27T13:28:14.858623+07:00",
                "UpdatedAt": "2025-08-28T20:53:05.54688+07:00",
                "DeletedAt": null,
                "tel": "999999998888",
                "email": "opxz7148@gmail.com",
                "id": "ccd99d76-2d7b-4e0c-80e1-fbecfa5e8886",
                "username": "OHM"
            },
            "first_name": "Pasu",
            "last_name": "Sasin",
            "program": null,
            "year": null,
            "soft_skill": [
                "Communicate",
                "Sigma"
            ],
            "resume_id": 1,
        }
        ```
- Return 400 if
    - Sending nothing or other content type not application/json
- Return 401 if
    - Authorization code not provided

## GET /company/myprofile
Retrieve company profile from database and response in JSON format
- Return 200 if
    - User is authorized as company
    ```
    Response body example:
    {
        "id": "<User unique id>",
        "User": {
            "ID": <No purpose>,
            "CreatedAt": "<Created time>",
            "UpdatedAt": "<Last updated time>",
            "DeletedAt": "<Delete time>",
            "tel": "<Telephone num>",
            "email": "<User email>",
            "id": "<User unique id>",
            "username": "<User username>"
        },
        "verified_status": "<Unverified, Pending, or Verified only>",
        "name": "Start UP 101",
        "overview": "This company have nothing special yet",
        "industry": "Big big D",
        "size": "XXS",
        "logo_id": 666,
        "banner_id": 999
    }
    ```
- Return 401 if
    - Failed to validate token
    - Access token expired
    - Unauthorized

- Return 500 if
    - Database error
    - Internal server error

## GET /file/{file ID}
return file in form of application/application-octet-stream
- Return 200 if
    - File is found and handle correctly
- Return 404 if
    - Can't find file with providded ID

# Edit profile
## PUT /cpsk/profile      
Update currently login CPSK student profile. This path require user authentication
- Request body schema
    ```
    {
    "first_name": "Pasu",
    "last_name": "Sasin",
    "User": {
        "tel": "999999998888"
    },
    "soft_skill": ["Communicate", "Sigma"],
    "program": "SKE",
    "year": "3"
    }
    ```
- Return 200 if
    - User are authenticated and sent valid profile data.
        ```
        Response body example: 
        {
            "id": "ccd99d76-2d7b-4e0c-80e1-fbecfa5e8886",
            "User": {
                "ID": 0,
                "CreatedAt": "2025-08-27T13:28:14.858623+07:00",
                "UpdatedAt": "2025-08-28T20:53:05.54688+07:00",
                "DeletedAt": null,
                "tel": "999999998888",
                "email": "opxz7148@gmail.com",
                "id": "ccd99d76-2d7b-4e0c-80e1-fbecfa5e8886",
                "username": "OHM"
            },
            "first_name": "Pasu",
            "last_name": "Sasin",
            "program": null,
            "year": null,
            "soft_skill": [
                "Communicate",
                "Sigma"
            ],
            "resume_id": 1,
        }
        ```
- Return 400 if
    - Sending nothing or other content type not application/json
- Return 401 if
    - Authorization code not provided

## PUT /company/profile
Edit company profile ,override record in database, and response in JSON format
- Return same result as [GET /company/myprofile](#get-companymyprofile)

## POST /cpsk/profile/resume 
Upload resume. This path require user authentication
File must sent in form of form-data
- Return 200 if
    - File are valid
    ```
    Response body example: 
    Currently it return user information same as /cpsk/myprofile , which is not intended, will fix next iteration
    ```
- Return 400 if
    - Sending nothing in payload
- Return 401 if
    - Authorization code not provided 

## POST /company/profile/logo
Upload or update logo of company
- Return 401 if
    - Same condition with GET /company/myprofile
- Return 413 if
    - File is larger than 10MB
- Return 415 if
    - File extension is not any of [.jpg, .jpeg, .png]
- Return 500 if
    - Unable to open or retrieve file
    - Database error
- Return 200 otherwise
    - Response with the same body as GET /company/myprofile

## POST /company/profile/banner
Upload or update banner of company
- Return and response with the same as POST /company/profile/logo

# Verification
## GET /get-companies (Admin only)
This endpoint will return all company users in the database. But you can put "status" query (case insensitive) to specify what `VerifiedStatus` of company you want to get.
- Example 1: Return array of company users where `VerifiedStatus = "Pending"`
```
http://localhost:8080/get-companies?status=pending
```
- Example 2: Return array of company users where `VerifiedStatus IN ("Pending", "Unverified")`
```
http://localhost:8080/get-companies?status=pending+unverified
```
- Example 3: Return array of all company users
```
http://localhost:8080/get-companies
```
- Example 4: Return empty array
```
http://localhost:8080/get-companies?status=jesus
```
- Response
```
{
    "results": [<Array of company user objects>]
}
```
- Return 200 if successfully return results
- Return 400 if user is unauthorized
- Return 401 if token validation fail
- Return 403 if not authorized as admin
- Return 500 if database error

## PUT /verify-company (Admin only)
Set status of given company id to given status
```
Example of request body
{
    "company_id": <Company user id>,
    "status": <Only "Verified" or "Unverified" (Case sensitive)>
}
```
- Response as company user object
- Return 200 if successfully return verify or un-verify company
- Return 400 if 
    - User is unauthorized
    - `company_id` or `status` not provided
    - `status` not match contraint
- Return 401 if token validation fail
- Return 403 if not authorized as admin
- Return 404 if the given `company_id` does not exist in the database
- Return 500 if database error

# Job Posting
## GET /jobpost 
Fetch all job post that are not expire
- Return 200 if able to query jobpost from DB properly
```
Response example: 
[
    {
        "id": 2,
        "company_id": "e4ee0c76-c583-4f52-8c70-c0f9848671c5",
        "title": "Vibecodeeeeeeeeeeeeeeeeeeeeeee",
        "desc": "Vibcoding",
        "req": "Using cursor",
        "location": "Online",
        "type": "Full-time",
        "salary": "",
        "tags": [
            "AI",
            "Vibecode"
        ],
        "post_time": "2025-09-10T14:47:16.413377Z"
    },
    {
        "id": 3,
        "company_id": "e4ee0c76-c583-4f52-8c70-c0f9848671c5",
        "title": "Ahhhh",
        "desc": "Vibcoding",
        "req": "Using cursor",
        "location": "Online",
        "type": "Full-time",
        "salary": "",
        "tags": [
            "AI",
            "Vibecode"
        ],
        "post_time": "2025-09-10T14:47:27.577512Z"
    }
]
```
- Return 400 if user is unauthorized
- Return 401 if token validation fail
- Return 403 if not authorized as company
- Return 500 if database error