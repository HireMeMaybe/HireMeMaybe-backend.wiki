- POST /auth/google/cpsk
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


- PUT /cpsk/profile         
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


- GET /cpsk/myprofile 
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

- POST /cpsk/profile/resume 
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

- GET /file/{file ID}
    return file in form of application/application-octet-stream
    - Return 200 if
        - File is found and handle correctly
    - Return 404 if
        - Can't find file with providded ID

- POST /auth/google/company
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

- GET /company/myprofile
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

- PUT /company/profile
Edit company profile ,override record in database, and response in JSON format
     - Return same result as GET /company/myprofile

- POST /company/profile/logo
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

- POST /company/profile/banner
Upload or update banner of company
    - Return and response with the same as POST /company/profile/logo