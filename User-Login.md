
## User Login

### **Login with Email and Password**
- **Endpoint:**
  ```
  POST http://localhost:8080/api/v2/auth/login
  ```
- **Request Body:**
  ```json
  {
    "email": "example@email.com",
    "password": "Password@123"
  }
  ```
- **Response Body:**
  ```json
  {
    "token": "YOUR_JWT_TOKEN",
    "user": {
      "id": 1,
      "firstName": "First Name",
      "lastName": "Last Name",
      "dob": "1111-11-11",
      "address": "User Address",
      "contact": "0000000000",
      "email": "example@email.com",
      "role": "ROLE_STUDENT",
      "disabled": false
    } 
  }
