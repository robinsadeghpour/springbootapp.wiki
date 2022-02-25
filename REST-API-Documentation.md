**Get all users**
----
  Returns information of all users or of all users by with a specific name

* **URL**

  `/api/users`

* **Method:**
  
  `GET`

* **Data Params**

   **Optional:**
 
   `name=[string]`

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** `{ id : 'a651faac-965e-11ec-b909-0242ac120002', name : 'sadeghpour', vorname : 'robin', mail: 'test@mail.com'}`
 
* **Error Response:**

  * **Code:** 204 NO_CONTENT<br />
    **Content:** `null`

  OR

  * **Code:** 500 INTERNAL_SERVER_ERROR<br />
    **Content:** `null`

**Get user by id**
----
  Returns information of a specific user

* **URL**

  `/api/users/{id}`

* **Method:**
  
  `GET`
  
*  **URL Params**
 
   `id=[string]`

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** `{ id : 'a651faac-965e-11ec-b909-0242ac120002', name : 'sadeghpour', vorname : 'robin', mail: 'test@mail.com'}`
 
* **Error Response:**

  * **Code:** 204 NO_CONTENT<br />
    **Content:** `null`

  OR

  * **Code:** 500 INTERNAL_SERVER_ERROR<br />
    **Content:** `null`

**Create user**
----
  Create new user
* **URL**

  `/api/users`

* **Method:**
  
  `POST`
  
* **Data Params**

   **Required:**
 
   `user=[object]`

* **Success Response:**

  * **Code:** 201 CREATED <br />
    **Content:** `{ id : 'a651faac-965e-11ec-b909-0242ac120002', name : 'sadeghpour', vorname : 'robin', mail: 'test@mail.com'}`
 
* **Error Response:**

  * **Code:** 500 INTERNAL_SERVER_ERROR<br />
    **Content:** `null`

**Update user**
----
  Update existing user
* **URL**

  `/api/users/{id}`

* **Method:**
  
  `PUT`
  
*  **URL Params**
 
   `id=[string]`

* **Data Params**

   **Required:**
 
   `user=[object]`

* **Success Response:**

  * **Code:** 201 CREATED <br />
    **Content:** `{ id : 'a651faac-965e-11ec-b909-0242ac120002', name : 'sadeghpour', vorname : 'robin', mail: 'test@mail.com'}`
 
* **Error Response:**

  * **Code:** 204 NO_CONTENT<br />
    **Content:** `null`

  OR

  * **Code:** 500 INTERNAL_SERVER_ERROR<br />
    **Content:** `null`

**Delete user**
----
  Delete a specific existing user by id
* **URL**

  `/api/users/{id}`

* **Method:**
  
  `DELETE`
  
*  **URL Params**

   `id=[string]`

* **Success Response:**

  * **Code:** 204 NO_CONTENT<br />
    **Content:** `null`
 
* **Error Response:**

  * **Code:** 500 INTERNAL_SERVER_ERROR<br />
    **Content:** `null`

**Delete all users**
----
  Delete all users
* **URL**

  `/api/users`

* **Method:**
  
  `DELETE`

* **Success Response:**

  * **Code:** 204 NO_CONTENT<br />
    **Content:** `null`
 
* **Error Response:**

  * **Code:** 500 INTERNAL_SERVER_ERROR<br />
    **Content:** `null`