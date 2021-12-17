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
```
{
    "first_name" : "John",
    "last_name" : "Doe",
    "phone" : "0708556010",
    "email": "johndoes@gmail.com",
    "password": "123456",
    "username": "johndoe",
    "token" : "322085",
    "lat": "",
    "lng": "",
    "device_name": "",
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
    "message": "Registration successful!"
}
```

## Login
***
* Endpoint: 'auth/login'
* Method: POST
* Body:
```
{
    "email": "admin@dev.com",
    "password": "12345678"
}
```
* Response
```
{
    "status": "success",
    "data": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJhdWQiOiIzIiwianRpIjoiMzMyYmM0NjIwMzEzODc4NWFlZWFhNGU1ZDU2NTQ4YzFmYjA4ODFkYzg1ZWUwMWMzMTQ0Yzk4ZWYyZTQ2Nzc2N2EzYjJjZTEyMDhiZWZmYTQiLCJpYXQiOjE2Mzk3NDY2NzQuMjk3MTEyLCJuYmYiOjE2Mzk3NDY2NzQuMjk3MTE1LCJleHAiOjE2NTU0NzE0NzQuMjg1MzI1LCJzdWIiOiIxIiwic2NvcGVzIjpbXX0.Kwj5y52f5pm_T1Tt8efaIKJDAZJuiu23JMrSQLDfXtlS0rkiJ7PK9pdgT8xn62CgGxL24Vi0gD5B1j3KBSPARnLty0T0qn39IrkMaZsHM3Caau893da75p_grWypoS9cOlQc-2MbHi5x5vjl_3I2WpjaNmxiQYNRmzJiIsIVNOSGhG4qd2wtuqmwokPztKxkc0-5nDAkvUJ93Num1Z1fv8U9SG07lb4PQ2zHxZIyHQCVhx5C4dU28GSVyBXMkG6GfZTKcLyp7RXOjoROBEFa76QGLze1VZ1xtY1u-uHE94AnS9_gxFDq0Le0FjRrn4339sYhdUODxjNDJVYpru-cQ2Vix1tCAeQux9RoNVkqQBe4rNCwGTyWSXn743lV22hCaUwyH6mKXBSQesVMAkvC1gouSRypgl0dmygXTPaNqysUFhXU_IrlXeNIs7HnB3QjjDE9rL62I3LxRsZtrtgiA3poskXSe6QolswSMD_SGlRn-qkUxR3I1KdW7rrtnYhTk8NKTcoOtoG0Sy0pEMIVxdriOVeYX0jN28VTGPKWV581ZcBt8RnZooN8zHwfCVo6XtA1H9oDFTLh0lxyTMDscCQakfVmbctH0btUt6739a-0lVRR8ClXRZYXEK8dcSznZVKH-u43T_qVPKCH5O8_8NkOoQsRQN-aPwuTEH2c3Vw",
        "user": {
            "id": 1,
            "first_name": "Admin",
            "last_name": "Dev",
            "username": "admindev",
            "phone": "0708556010",
            "email": "admin@dev.com",
            "email_verified_at": "2021-12-17T12:46:32.000000Z",
            "device_name": "PostmanRuntime/7.26.8",
            "profile_image": null,
            "lat": null,
            "lng": null,
            "created_at": "2021-12-17T12:46:32.000000Z",
            "updated_at": "2021-12-17T13:10:52.000000Z"
        }
    },
    "message": "Logged in successfully!"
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