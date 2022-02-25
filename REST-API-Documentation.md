**Get all Users**
----
  Returns information of all ussers

* **URL**

  `/users`

* **Method:**
  
  `GET`

  `GET` | `POST` | `DELETE` | `PUT`
  
*  **URL Params**

   <_If URL params exist, specify them in accordance with name mentioned in URL section. Separate into optional and required. Document data constraints._> 

   **Required:**
 
   `id=[integer]`

   **Optional:**
 
   `photo_id=[alphanumeric]`

* **Data Params**

  <_If making a post request, what should the body payload look like? URL Params rules apply here too._>

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : 12 }`
 
* **Error Response:**

  * **Code:** 204 NO_CONTENT<br />
    **Content:** `null`

  OR

  * **Code:** 500 INTERNAL_SERVER_ERROR<br />
    **Content:** `null`
