## Generate OTP
***
* Endpoint: 'auth/generate/otp'
* Method: POST
* Body:
```
{
    "email" : "johndo1es@gmail.com",
    "username": "johndoe"
}
```
* Response
```
{
    "status": "success",
    "data": {
        "status": true,
        "message": "OTP generated"
    },
    "message": "Otp sent to registered email: johndo1es@gmail.com"
}
```

## Register And Verify OTP
***
* Endpoint: 'auth/register'
* Method: POST
* Body:
* Response

## Login
***
* Endpoint: 'auth/login'
* Method: POST
* Body:
```
{
    "first_name" : "John",
    "last_name" : "Doe",
    "phone" : "0708556010",
    "email": "johndoes@gmail.com",
    "password": "123456",
    "username": "johndoe",
    "token" : "322085"
}
```
* Response
```
{
    "status": "success",
    "data": {
        "user": {
            "first_name": "John",
            "last_name": "Doe",
            "email": "johndoes@gmail.com",
            "username": "johndoe",
            "phone": "0708556010",
            "lat": null,
            "lng": null,
            "device_name": "PostmanRuntime/7.26.8",
            "updated_at": "2021-12-17T09:31:39.000000Z",
            "created_at": "2021-12-17T09:31:39.000000Z",
            "id": 1,
            "email_verified_at": "2021-12-17T09:31:39.000000Z"
        }
    },
    "message": "200"
}
```

## Logout
***
* Endpoint: 'auth/logout'
* Method: GET
* Body:
* Header
 'Authorization': 'Bearer {jwt_token}'
* Response
```
{
    "status": "success",
    "data": [
        "Successfully logged out"
    ],
    "message": "200"
}
```

## Forgot Password
***
* Endpoint: 'auth/forgot-password'
* Method: GET
* Body:
```
{
    "email" : "johndoe@gmail.com"
}
```
* Response
```
{
    "status": "success",
    "data": [],
    "message": "Please check your email address"
}
```

## Reset Password
***
* Endpoint: 'auth/reset-password'
* Method: GET
* Body:
```
{
    "token": "HCFlr6",
    "email": "johndoe@gmail.com",
    "password": "12345678"
}
```
* Response
```
{
    "status": "success",
    "data": [],
    "message": "Success!!, Password has been updated."
}
```