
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
      "id": 5,
      "firstName": "Vinuth",
      "lastName": "Sri Arampath",
      "dob": "2004-09-18",
      "address": "75/6A Kottikawaththa Road, Gothatuwa New Town, Angoda",
      "contact": "0719401853",
      "email": "vinuthsriarampath.testing@outlook.com",
      "role": "ROLE_STUDENT",
      "disabled": false
    } 
  }
