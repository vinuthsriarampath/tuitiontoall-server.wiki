## User Registration
Users can register as an **Institute, Teacher, or Student** using the following API endpoints.

### **Institute Registration**
- **Endpoint:**
  ```
  POST http://localhost:8080/api/v2/auth/register/institute
  ```
- **Request Body:**
  ```json
  {
    "instituteName": "Sample Institute",
    "address": "sample address",
    "contact": "0000000000",
    "email": "example@email.com",
    "password": "Password@123"
  }
  ```
- **Response Body:**
  ```json
  {
    "message": "Institute Registered Successfully!",
    "data": {
      "id": 61,
      "instituteName": "Sample Institute",
      "address": "sample address",
      "contact": "0000000000",
      "email": "example@email.com",
      "role": "ROLE_INSTITUTE",
      "disabled": false
    }    
  }
  ```

### **Teacher Registration**
- **Endpoint:**
  ```
  POST http://localhost:8080/api/v2/auth/register/teacher
  ```
- **Request Body:**
  ```json
  {
    "firstName": "SampleFirstName",
    "lastName": "SampleLastName",
    "dob": "yyyy-mm-dd",
    "address": "sample address",
    "contact": "0000000000",
    "email": "example@email.com",
    "password": "Password@123"
  }
  ```
- **Response Body:**
  ```json
  {
    "message": "Teacher Registered Successfully!",
    "data": {
      "id": 62,
      "firstName": "SampleFirstName",
      "lastName": "SampleLastName",
      "dob": "yyyy-mm-dd",
      "address": "sample address",
      "contact": "0000000000",
      "email": "example@email.com",
      "role": "ROLE_TEACHER",
      "disabled": false
    }    
  }
  ```

### **Student Registration**
- **Endpoint:**
  ```
  POST http://localhost:8080/api/v2/auth/register/student
  ```
- **Request Body:**
  ```json
  {
    "firstName": "SampleFirstName",
    "lastName": "SampleLastName",
    "dob": "yyyy-mm-dd",
    "address": "sample address",
    "contact": "0000000000",
    "email": "example@email.com",
    "password": "Password@123"
  }
  ```
- **Response Body:**
  ```json
  {
    "message": "Student Registered Successfully!",
    "data": {
      "id": 62,
      "firstName": "SampleFirstName",
      "lastName": "SampleLastName",
      "dob": "yyyy-mm-dd",
      "address": "sample address",
      "contact": "0000000000",
      "email": "example@email.com",
      "role": "ROLE_STUDENT",
      "disabled": false
    }    
  }
  ```

---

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
  
