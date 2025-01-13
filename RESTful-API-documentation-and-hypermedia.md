# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must modify their API to use hypermedia following REST principles and document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is recommended that all your resources are connected (linking to other resources). <strong>Anyhow, you cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 15 points)</strong>
</summary>

<bloquote>
You can get a maximum of 15 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Hypermedia
## Resource relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Include a state diagram of your application, with all the application states. Each resource must be an application state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image

https://ibb.co/g4CsmZ1
---
## Hypermedia implementation 

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code of the RESTful API incorporating hypermedia. The source coude should be documented using the same quality criteria in Deliverable 3. Please, remember to include original source if you have not written the code (even if you have used an AI).</li>
	<li>Necessary scripts to run your server</li>
	<li>The README.md file with all the information described in the Deliverable 3. </li>
</ol></bloquote>

</details>

---
<details>
<summary>:bookmark_tabs:&nbsp;&nbsp;<strong>Running the Server</strong></summary>
<p>

1. **Start the server:**
    ```sh
    node server.js
    ```

2. **Access the API:**
    The API will be available at `http://localhost:3001/api/`

</p>
</details>

---

### RESTful API testing using hypermedia
<details>
<summary>:warning:&nbsp;&nbsp;<strong>Issues Identified During Testing</strong></summary>
<p>

**1. Inconsistent Route Handling**

During functional testing, it was observed that the API routes were inconsistent in certain cases. Specifically:

- **Issue:** The **GET** `/api/auth/users/{id}` endpoint sometimes failed to retrieve user details correctly when provided with valid IDs.
- **Example:** 
  - The route **`/api/auth/users/123`** correctly fetched details for user ID 123.
  - However, the route **`/api/auth/users/123/`** (with a trailing slash) resulted in a **404 Not Found** error.

**2. Discrepancies in Error Messages**

Another issue identified was the inconsistency in error messages returned by the API:

- **Issue:** Error messages varied in format and content, leading to confusion.
- **Examples:** 
  - When a request was made to an invalid endpoint, the error message sometimes was **"User not found"**.
  - At other times, the error message included **"Unauthorized: User not found"**.

This lack of uniformity in error messages made it difficult to handle errors effectively.

**3. Missing API Endpoints for Hypermedia Links**

Functional testing also revealed that some hypermedia links in the API responses pointed to endpoints that were not implemented or exposed:

- **Issue:** Hypermedia links included in responses referred to non-existent endpoints.
- **Examples:** 
  - The response for retrieving user details included links such as **`self: /api/messages/channels/${channelId}/messages/${messageId}`** and **`channelMessages: /api/channels/${channelId}/messages`**, but these endpoints were not available in the current API implementation.

</p>
</details>

<details>
<summary><strong>Running Tests</strong></summary>
<p>
**Install Dependencies:**  
Ensure all necessary libraries are installed:
```sh
npm install
```
Run Tests:
Execute the test suite using Jest:

```sh
npx jest
```
Test Scripts:
Add test scripts to package.json:
```sh
"scripts": {
  "test": "jest"
}
```
</p>
</details>

---
## Justification on Hypermedia Implementation

<details>
<summary>:bookmark_tabs:&nbsp;&nbsp;<strong>Media Type and Link Relations</strong></summary>
<p>

**Media Type: JSON**

- **Compact and Readable:** JSON’s structure is clean and easy to understand, which aids in debugging and maintaining code, especially in messaging applications.

- **Efficient Data Exchange:** JSON’s lightweight nature reduces overhead, which is crucial for performance in real-time messaging scenarios where speed and efficiency are vital.

- **Cross-Platform Compatibility:** JSON is universally supported by modern programming languages and frameworks, facilitating integration across various platforms and devices.

- **Structured Data:** JSON effectively represents complex data structures such as messages, users, and metadata, which are common in messaging applications.

**Custom Link Relations**

- **`self`:** Links to the current resource, essential for clear navigation and referencing.

- **`user`:** Directs to user profiles, filling the gap left by IANA which lacks a specific relation for this.

- **`channel`:** Indicates links to channels, as IANA does not cover this relation type.

- **`messages`:** Points to collections of messages, helping to organize and access them effectively.

- **`createMessage`:** Specifies where to create new messages, addressing the need for creation actions not covered by IANA.

- **`createChannel`:** Indicates where to create new channels, providing clarity for users on how to initiate channel creation.

**Connectedness in Our API**

- **Hypermedia Links (HATEOAS):** Each API response includes hypermedia links allowing clients to navigate to related resources. For example, a user profile response includes links to related resources like orders and reviews. This dynamic linking enables clients to explore the API efficiently and discover related data without hardcoded URLs.

- **Custom Link Relations:** I could use custom link relations (e.g., `user:profile`, `order:details`, `product:review`) to provide specific and meaningful connections between resources. These relations clarify the purpose of each link and enhance the navigability and usability of the API. But it was not in the scope of work.

- **Consistent Navigation Patterns:** We employ consistent patterns for pagination and resource navigation, such as `next`, `previous`, and `self` links. This consistency helps clients traverse paginated results and access different parts of the resource efficiently.

- **Resource Metadata:** Our responses include metadata that provides context for the resources and links. Examples include pagination information, related resource links, and action links, which help clients understand the structure and state of the data they are working with.

</p>
</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


<details>
<summary>:bookmark_tabs:&nbsp;&nbsp;<strong>User Resource</strong></summary>
<p>

**HTTP Methods Exposed:**

- **POST** `/api/auth/users`: Register a new user
- **GET** `/api/auth/users/:id`: Get user details
- **PUT** `/api/auth/users/:id`: Update user details
- **DELETE** `/api/auth/users/:id`: Delete a user
- **POST** `/api/auth/login`: Login a user

**Headers:**

- **Request Headers:**
  - `Content-Type: application/json`
  - `Authorization: Bearer <token>` (for authenticated endpoints)
- **Response Headers:**
  - `Content-Type: application/json`

**Media Type:**

- `application/json`

**HTTP Request Body:**

- **POST** `/api/auth/users`
    ```json
    {
      "username": "testuser",
      "email": "testuser@example.com",
      "password": "password123"
    }
    ```

- **POST** `/api/auth/login`
    ```json
    {
      "email": "testuser@example.com",
      "password": "password123"
    }
    ```

- **PUT** `/api/auth/users/:id`
    ```json
    {
      "username": "newusername",
      "email": "newemail@example.com"
    }
    ```

**HTTP Response Body:**

- **POST** `/api/auth/users` (success)
    ```json
    {
      "user": {
        "_id": "123456789012345678901234",
        "username": "testuser",
        "email": "testuser@example.com"
      },
      "links": {
        "self": "/api/auth/users/123456789012345678901234",
        "login": "/api/auth/login",
        "updateUser": "/api/auth/users/123456789012345678901234",
        "deleteUser": "/api/auth/users/123456789012345678901234"
      }
    }
    ```

- **POST** `/api/auth/login` (success)
    ```json
    {
      "token": "jwt_token",
      "links": {
        "self": "/api/auth/users/123456789012345678901234",
        "updateUser": "/api/auth/users/123456789012345678901234",
        "deleteUser": "/api/auth/users/123456789012345678901234",
        "createChannel": "/api/channels/channels",
        "viewChannels": "/api/channels/channels"
      }
    }
    ```

- **GET** `/api/auth/users/:id` (success)
    ```json
    {
      "user": {
        "_id": "123456789012345678901234",
        "username": "testuser",
        "email": "testuser@example.com"
      },
      "links": {
        "self": "/api/auth/users/123456789012345678901234",
        "updateUser": "/api/auth/users/123456789012345678901234",
        "deleteUser": "/api/auth/users/123456789012345678901234",
        "createChannel": "/api/channels/channels",
        "viewChannels": "/api/channels/channels"
      }
    }
    ```

**Error Conditions:**

- **POST** `/api/auth/users` (error - user already exists)
  - **Status Code:** 400
    ```json
    {
      "error": "User already exists"
    }
    ```

- **POST** `/api/auth/login` (error - invalid credentials)
  - **Status Code:** 401
    ```json
    {
      "error": "Invalid email or password"
    }
    ```

- **GET** `/api/auth/users/:id` (error - unauthorized)
  - **Status Code:** 401
    ```json
    {
      "error": "Unauthorized"
    }
    ```

- **GET** `/api/auth/users/:id` (error - not found)
  - **Status Code:** 404
    ```json
    {
      "error": "User not found"
    }
    ```

**Link Relations:**

- `user-register`: **POST** `/api/auth/users`
- `user-login`: **POST** `/api/auth/login`
- `user-details`: **GET** `/api/auth/users/:id`
- `user-update`: **PUT** `/api/auth/users/:id`
- `user-delete`: **DELETE** `/api/auth/users/:id`

</p>
</details>

<details>
<summary>:bookmark_tabs:&nbsp;&nbsp;<strong>Channel Resource</strong></summary>
<p>

**HTTP Methods Exposed:**

- **POST** `/api/channels/channels`: Create a new channel
- **GET** `/api/channels/channels/:id`: Get channel details
- **PUT** `/api/channels/channels/:id`: Update channel details
- **DELETE** `/api/channels/channels/:id`: Delete a channel

**Headers:**

- **Request Headers:**
  - `Content-Type: application/json`
  - `Authorization: Bearer <token>`
- **Response Headers:**
  - `Content-Type: application/json`

**Media Type:**

- `application/json`

**HTTP Request Body:**

- **POST** `/api/channels/channels`
    ```json
    {
      "name": "Test Channel",
      "description": "Channel description"
    }
    ```

- **PUT** `/api/channels/channels/:id`
    ```json
    {
      "name": "Updated Channel",
      "description": "Updated description"
    }
    ```

**HTTP Response Body:**

- **POST** `/api/channels/channels` (success)
    ```json
    {
      "channel": {
        "_id": "567890123456789012345678",
        "name": "Test Channel",
        "description": "Channel description"
      },
      "links": {
        "self": "/api/channels/channels/567890123456789012345678",
        "updateChannel": "/api/channels/channels/567890123456789012345678",
        "deleteChannel": "/api/channels/channels/567890123456789012345678",
        "sendMessage": "/api/messages/channels/567890123456789012345678/messages",
        "getMessages": "/api/messages/channels/567890123456789012345678/messages"
      }
    }
    ```

- **GET** `/api/channels/channels/:id` (success)
    ```json
    {
      "channel": {
        "_id": "567890123456789012345678",
        "name": "Test Channel",
        "description": "Channel description"
      },
      "links": {
        "self": "/api/channels/channels/567890123456789012345678",
        "updateChannel": "/api/channels/channels/567890123456789012345678",
        "deleteChannel": "/api/channels/channels/567890123456789012345678",
        "sendMessage": "/api/messages/channels/567890123456789012345678/messages",
        "getMessages": "/api/messages/channels/567890123456789012345678/messages"
      }
    }
    ```

**Error Conditions:**

- **POST** `/api/channels/channels` (error - missing name)
  - **Status Code:** 400
    ```json
    {
      "error": "Channel name is required"
    }
    ```

- **GET** `/api/channels/channels/:id` (error - not found)
  - **Status Code:** 404
    ```json
    {
      "error": "Channel not found"
    }
    ```

- **PUT** `/api/channels/channels/:id` (error - unauthorized)
  - **Status Code:** 401
    ```json
    {
      "error": "Unauthorized"
    }
    ```

**Link Relations:**

- `channel-create`: **POST** `/api/channels/channels`
- `channel-details`: **GET** `/api/channels/channels/:id`
- `channel-update`: **PUT** `/api/channels/channels/:id`
- `channel-delete`: **DELETE** `/api/channels/channels/:id`
- `channel-messages`: **GET** `/api/messages/channels/:id/messages`
- `send-message`: **POST** `/api/messages/channels/:id/messages`

</p>
</details>

<details>
<summary>:bookmark_tabs:&nbsp;&nbsp;<strong>Message Resource</strong></summary>
<p>

**HTTP Methods Exposed:**

- **POST** `/api/messages/channels/:channelId/messages`: Send a message in a channel
- **GET** `/api/messages/channels/:channelId/messages`: Get messages from a channel
- **DELETE** `/api/messages/messages/:messageId`: Delete a message

**Headers:**

- **Request Headers:**
  - `Content-Type: application/json`
  - `Authorization: Bearer <token>`
- **Response Headers:**
  - `Content-Type: application/json`

**Media Type:**

- `application/json`

**HTTP Request Body:**

- **POST** `/api/messages/channels/:channelId/messages`
    ```json
    {
      "content": "Hello, world!"
    }
    ```

**HTTP Response Body:**

- **POST** `/api/messages/channels/:channelId/messages` (success)
    ```json
    {
      "message": {
        "_id": "890123456789012345678901",
        "content": "Hello, world!",
        "channelId": "567890123456789012345678",
        "createdAt": "2024-07-28T12:00:00Z"
      },
      "links": {
        "self": "/api/messages/messages/890123456789012345678901",
        "deleteMessage": "/api/messages/messages/890123456789012345678901"
      }
    }
    ```

- **GET** `/api/messages/channels/:channelId/messages` (success)
    ```json
    {
      "messages": [
        {
          "_id": "890123456789012345678901",
          "content": "Hello, world!",
          "channelId": "567890123456789012345678",
          "createdAt": "2024-07-28T12:00:00Z"
        },
        {
          "_id": "890123456789012345678902",
          "content": "Second message",
          "channelId": "567890123456789012345678",
          "createdAt": "2024-07-28T12:05:00Z"
        }
      ],
      "links": {
        "self": "/api/messages/channels/567890123456789012345678/messages",
        "sendMessage": "/api/messages/channels/567890123456789012345678/messages"
      }
    }
    ```

- **DELETE** `/api/messages/messages/:messageId` (success)
    ```json
    {
      "message": "Message has been deleted successfully",
      "links": {
        "self": "/api/messages/messages/890123456789012345678901"
      }
    }
    ```

**Error Conditions:**

- **POST** `/api/messages/channels/:channelId/messages` (error - missing content)
  - **Status Code:** 400
    ```json
    {
      "error": "Message content is required"
    }
    ```

- **GET** `/api/messages/channels/:channelId/messages` (error - unauthorized)
  - **Status Code:** 401
    ```json
    {
      "error": "Unauthorized"
    }
    ```

- **DELETE** `/api/messages/messages/:messageId` (error - not found)
  - **Status Code:** 404
    ```json
    {
      "error": "Message not found"
    }
    ```

**Link Relations:**

- `send-message`: **POST** `/api/messages/channels/:channelId/messages`
- `get-messages`: **GET** `/api/messages/channels/:channelId/messages`
- `delete-message`: **DELETE** `/api/messages/messages/:messageId`

</p>
</details>


---

### Acknowledgments
This document was refined and formatted with the assistance of OpenAI's ChatGPT. ChatGPT provided suggestions on language, formatting, and clarity.


## Resources allocation
Umer Abdullah Yaseen
