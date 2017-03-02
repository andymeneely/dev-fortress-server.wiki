# WARNING: This page is actively being worked on. This documentation is not guaranteed to be up to date.

## Quick Links
* [Authentication](#authentication)

## Authentication

Authentication in Dev-Fortress relies on [JSON Web Tokens](https://jwt.io) for authenticating and authorizing requests. Consumers of the API should store the token locally and set it in the Authorization header like so:  
```Authorization: Bearer [YOUR_JSON_WEB_TOKEN]```  
Currently, tokens are signed and valid for 7 days after creation.

Seed data is included to setup an Admin user. By default, the username is `admin` and the password is `password`. **This password should be changed prior to deploying the application to any exposed environment.**

* Logging in
  * **Pre-requisite:** The user account exists.
  * **Request**:
    * **URL:** `POST /api/user/login`
    * **Body:** 
    ```json
    {
        "username": "JohnDoe",
        "password": "abc123"
    }
    ```