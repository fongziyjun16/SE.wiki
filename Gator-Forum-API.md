#### Context Info

- IP: 157.245.81.46
- Port: 10010

#### User

- Context Path: "/user"

##### login

- Path: "/login"
- Method: POST
- Parameters:
  - username string
  - password string
    - MD5 encoding
- Return
  - success:
    - token

##### register

- Path: "/register"
- Method: POST
- Parameters:
  - username string
  - password string
    - MD5 encoding
- Return
  - success:
    - "success"

#### change password

 - Path: "/changePassword "
 - Method: POST
 - Parameters:
	 - username string
	 - password string
		 - MD5 encoding
 - Return
	 - success:
		 - "success"

#### delete user

 - Path: "/deleteUser"
 - Method: POST
 - Parameters:
	 - username string
	 - password string
		 - MD5 encoding
 - Return
	 - success:
		 - "success"

##### refresh

- Path: "refresh"
- Method: POST
- Parameter:
  - token string
    - in cookie
- Return
  - success:
    - new token string

### Admin

 -   Context Path: "/admin"

#### login

 - Path: "/login"
 - Method: POST
 - Parameters:
	 - username string
	 - password string
		 - MD5 encoding
 - Return
	 - success:
		 - token
 
#### register

 - Path: "/register"
 - Method: POST
 - Parameters:
	 - username string
	 - password string
		 - MD5 encoding
 - Return
	 - success:
		 - "successful"

#### change password

 - Path: "/changePassword "
 - Method: POST
 - Parameters:
	 - username string
	 - password string
		 - MD5 encoding
 - Return
	 - success:
		 - "success"

#### delete admin user

 - Path: "/deleteAdmin"
 - Method: POST
 - Parameters:
	 - username string
	 - password string
		 - MD5 encoding
 - Return
	 - success:
		 - "success"