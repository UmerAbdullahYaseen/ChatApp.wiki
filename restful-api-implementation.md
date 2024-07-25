# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>:bookmark_tabs:&nbsp;&nbsp;<strong>List of Implemented Resources</strong></summary>

### List of Implemented Resources

| **Resource Name**   | **Resource URL**                       | **Resource Description**                                    | **Supported Methods**    | **Implemented** |
|---------------------|----------------------------------------|-------------------------------------------------------------|--------------------------|------------------|
| User                | `/api/auth/users`                      | Manage user registration, login, and user details.         | GET, POST, DELETE        | Yes              |
| User Details        | `/api/auth/users/:userId`              | Retrieve or delete a specific user by ID.                  | GET, DELETE              | Yes              |
| Channel             | `/api/channels`                        | List all channels or create a new channel.                 | GET, POST                | Yes              |
| Channel Details     | `/api/channels/:channelId`             | Retrieve, update, or delete a specific channel by ID.      | GET, PUT, DELETE         | Yes              |
| Message             | `/api/messages/:messageId`             | Delete a specific message by ID.                           | DELETE                   | Yes              |
| Channel Messages    | `/api/channels/:channelId/messages`    | Send a message to or retrieve messages from a specific channel. | GET, POST                | Yes              |

### Unimplemented Resources

While the following resources are not implemented yet, they are worth mentioning for potential future development:

| **Resource Name**    | **Resource URL**                      | **Resource Description**                                | **Supported Methods** | **Implemented** |
|----------------------|---------------------------------------|---------------------------------------------------------|-----------------------|------------------|
| Password Recovery    | `/api/auth/forgot-password`           | Request password reset instructions.                   | POST                  | No               |
| Password Reset       | `/api/auth/reset-password`            | Reset the user password with a token.                  | POST                  | No               |

</details>

---

## Basic implementation

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Project Overview</strong>
</summary>
<p>This project is a Node.js RESTful API for managing users, channels, and messages. The API uses MongoDB for the database, with Mongoose as the ODM, and JWT for authentication.</p>
</details>

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Dependencies</strong>
</summary>
<p>
<ul>
    <li>`bcrypt`</li>
    <li>`jsonwebtoken`</li>
    <li>`express`</li>
    <li>`mongoose`</li>
    <li>`cors`</li>
    <li>`dotenv`</li>
</ul>
</p>
</details>

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Setup Instructions</strong>
</summary>
<p>
1. **Clone the repository:**
    ```sh
    git clone https://github.com/yourusername/yourrepository.git
    cd yourrepository
    ```

2. **Install dependencies:**
    ```sh
    npm install
    ```

3. **Configure environment variables:**
    Create a `.env` file in the root of your project and add the following:
    ```
    PORT=3001
    JWT_SECRET=your_jwt_secret_key
    MONGO_URI=your_mongodb_uri
    ```
</p>
</details>

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Database Setup</strong>
</summary>
<p>
1. **Connect to MongoDB:**
    Ensure you have a MongoDB instance running. You can use MongoDB Atlas for a cloud-based solution or run a local MongoDB server.

2. **Populate the Database:**
    You can manually add data using a MongoDB client like Compass or create seed scripts to populate the database.
</p>
</details>

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Running the Server</strong>
</summary>
<p>
1. **Start the server:**
    ```sh
    npm start
    ```

2. **Access the API:**
    The API will be available at `http://localhost:3001/api/`
</p>
</details>

<details>
<summary>:bookmark_tabs:&nbsp;&nbsp;<strong>API Endpoints</strong></summary>
<p>

### Auth Endpoints

<details>
<summary><strong>Register a new user</strong></summary>

- **URL:** `/api/auth/users`  
- **Method:** `POST`  
- **Description:** Registers a new user.  
- **Body Parameters:**  
  - `username` (String) - The user's username.  
  - `email` (String) - The user's email.  
  - `password` (String) - The user's password.  
- **Responses:**  
  - `201 Created` - User created successfully.  
  - `400 Bad Request` - User already exists or validation error.  

</details>

<details>
<summary><strong>Login</strong></summary>

- **URL:** `/api/auth/login`  
- **Method:** `POST`  
- **Description:** Logs in a user.  
- **Body Parameters:**  
  - `email` (String) - The user's email.  
  - `password` (String) - The user's password.  
- **Responses:**  
  - `200 OK` - Returns a JWT token.  
  - `401 Unauthorized` - Invalid credentials.  
  - `404 Not Found` - User not found.  

</details>

<details>
<summary><strong>Get all users</strong></summary>

- **URL:** `/api/auth/users`  
- **Method:** `GET`  
- **Description:** Retrieves a list of all users.  
- **Responses:**  
  - `200 OK` - Returns a list of users.  
  - `500 Internal Server Error` - Error fetching users.  

</details>

<details>
<summary><strong>Get user by ID</strong></summary>

- **URL:** `/api/auth/allusers/:userId`  
- **Method:** `GET`  
- **Description:** Retrieves a user by ID.  
- **Responses:**  
  - `200 OK` - Returns user data.  
  - `404 Not Found` - User not found.  
  - `500 Internal Server Error` - Error fetching user.  

</details>

<details>
<summary><strong>Delete user</strong></summary>

- **URL:** `/api/auth/users/:userId`  
- **Method:** `DELETE`  
- **Description:** Deletes a user by ID.  
- **Responses:**  
  - `200 OK` - User deleted successfully.  
  - `404 Not Found` - User not found.  
  - `500 Internal Server Error` - Error deleting user.  

</details>

### Channel Endpoints

<details>
<summary><strong>Create a new channel</strong></summary>

- **URL:** `/api/channels`  
- **Method:** `POST`  
- **Description:** Creates a new channel.  
- **Body Parameters:**  
  - `name` (String) - The name of the channel.  
  - `description` (String) - The description of the channel.  
- **Responses:**  
  - `201 Created` - Channel created successfully.  
  - `400 Bad Request` - Channel name already exists.  
  - `500 Internal Server Error` - Error creating channel.  

</details>

<details>
<summary><strong>Get all channels</strong></summary>

- **URL:** `/api/channels`  
- **Method:** `GET`  
- **Description:** Retrieves a list of all channels.  
- **Responses:**  
  - `200 OK` - Returns a list of channels.  
  - `500 Internal Server Error` - Error fetching channels.  

</details>

<details>
<summary><strong>Get channel details</strong></summary>

- **URL:** `/api/channels/:channelId`  
- **Method:** `GET`  
- **Description:** Retrieves details of a specific channel.  
- **Responses:**  
  - `200 OK` - Returns channel details.  
  - `404 Not Found` - Channel not found.  
  - `500 Internal Server Error` - Error fetching channel details.  

</details>

<details>
<summary><strong>Update channel</strong></summary>

- **URL:** `/api/channels/:channelId`  
- **Method:** `PUT`  
- **Description:** Updates a channel by ID.  
- **Body Parameters:**  
  - `name` (String) - The name of the channel.  
  - `description` (String) - The description of the channel.  
- **Responses:**  
  - `200 OK` - Channel updated successfully.  
  - `400 Bad Request` - Invalid channel ID.  
  - `404 Not Found` - Channel not found.  
  - `500 Internal Server Error` - Error updating channel.  

</details>

<details>
<summary><strong>Delete channel</strong></summary>

- **URL:** `/api/channels/:channelId`  
- **Method:** `DELETE`  
- **Description:** Deletes a channel by ID.  
- **Responses:**  
  - `200 OK` - Channel deleted successfully.  
  - `404 Not Found` - Channel not found.  
  - `500 Internal Server Error` - Error deleting channel.  

</details>

### Message Endpoints

<details>
<summary><strong>Send a message to a channel</strong></summary>

- **URL:** `/api/messages/channels/:channelId/messages`  
- **Method:** `POST`  
- **Description:** Sends a message to a specific channel.  
- **Body Parameters:**  
  - `content` (String) - The content of the message.  
- **Responses:**  
  - `201 Created` - Message sent successfully.  
  - `500 Internal Server Error` - Error sending message.  

</details>

<details>
<summary><strong>Get messages for a specific channel</strong></summary>

- **URL:** `/api/messages/channels/:channelId/messages`  
- **Method:** `GET`  
- **Description:** Retrieves messages for a specific channel.  
- **Responses:**  
  - `200 OK` - Returns a list of messages.  
  - `500 Internal Server Error` - Error fetching messages.  

</details>

<details>
<summary><strong>Delete a message</strong></summary>

- **URL:** `/api/messages/:messageId`  
- **Method:** `DELETE`  
- **Description:** Deletes a message by ID.  
- **Responses:**  
  - `200 OK` - Message deleted successfully.  
  - `500 Internal Server Error` - Error deleting message.  

</details>
</p>
</details>

<details>
<summary>:bookmark_tabs:&nbsp;&nbsp;<strong>Error Handling</strong></summary>
<p>
The API returns standard HTTP status codes to indicate success or failure of an API request. Error responses include a message explaining the error.

- `200 OK` - Request succeeded.
- `400 Bad Request` - The request could not be understood or was missing required parameters.
- `401 Unauthorized` - Authentication failed or user does not have permissions for the desired action.
- `404 Not Found` - Resource was not found.
- `500 Internal Server Error` - An error occurred on the server.
</p>
</details>

### RESTful API testing
# RESTful API Testing

## <details>
<summary>Code Repository Contents</summary>

The code repository contains the following:

**Test Files:**

- **auth.test.js** - Tests for user authentication and management.
- **channel.test.js** - Tests for channel operations.
- **message.test.js** - Tests for message operations.

**Test Setup:**

- **setup.js** - Initializes an in-memory MongoDB database for testing.

**Dependencies:**

- External libraries used for testing.

**Database Setup:**

- Scripts to automatically populate the database if needed.

**README.md:**

- Instructions on running the tests.
- Discussion of main errors detected during functional testing.

</details>

## <details>
<summary>Test Files and Functionality</summary>

### auth.test.js

This file tests the user authentication and management endpoints.

**Test user registration:**

- Tests successful registration of a new user.
- Validates that the response contains the user property.

**Test user login:**

- Tests login functionality and token generation.
- Validates that the response contains the token.

**Test getting user details with invalid token:**

- Ensures that requests with invalid tokens return a 401 Unauthorized status.

**Test user registration with existing email:**

- Tests registration with an already existing email.
- Ensures the response returns a 400 Bad Request status.

**Test user deletion:**

- Tests successful deletion of a user.
- Validates that the response status is 200 OK.

**After All Hook:**

- Cleans up by deleting any created users.

### channel.test.js

This file tests the channel management endpoints.

**Setup:**

- Logs in and obtains a token.
- Creates a channel for testing.

**Test creating a new channel:**

- Tests the creation of a new channel.
- Validates the response contains the channel property and captures the channelId.

**Test getting channel details:**

- Tests retrieval of channel details using the channelId.
- Ensures the response contains the channel property.

**Test updating channel details:**

- Tests updating the channel details.
- Validates that the response message is 'Channel updated successfully'.

**Test deleting a channel:**

- Tests successful deletion of a channel.
- Ensures the response message is 'Channel deleted successfully'.

**After All Hook:**

- Cleans up by deleting any created channels.

### message.test.js

This file tests message-related endpoints.

**Setup:**

- Registers a new user and logs in to get a token.
- Creates a channel for testing.

**Test sending a message:**

- Tests sending a message to a channel.
- Validates the response contains the content and captures the messageId.

**Test getting messages from a channel:**

- Tests retrieval of messages from a channel.
- Ensures the response contains the messages property.

**Test deleting a message:**

- Tests successful deletion of a message.
- Validates the response message is 'Message has been deleted successfully'.

**After All Hook:**

- Cleans up by deleting any created messages and channels.

</details>

## <details>
<summary>External Libraries</summary>

- **Jest** - Test runner and assertion library.
- **Supertest** - HTTP assertions for testing endpoints.
- **MongoMemoryServer** - In-memory MongoDB server for testing.

</details>

## <details>
<summary>Running Tests</summary>

**Install Dependencies:**

Ensure all necessary libraries are installed:
```bash
npm install

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>
<details>
<summary>:bookmark_tabs:&nbsp;&nbsp;<strong>REST Principles</strong></summary>

1. **Addressability**  
   Addressability refers to the ability of a resource to be uniquely identified by a URL. In REST, every resource should have a unique URL that allows it to be accessed and manipulated independently.

   - **User Resources:** Users can be accessed via the URL `/api/auth/users/:userId`, where `:userId` is the unique identifier for a user.
   - **Channel Resources:** Channels are managed via URLs such as `/api/channels/:channelId`, where `:channelId` uniquely identifies each channel.
   - **Message Resources:** Messages are identified and accessed via `/api/messages/:messageId`.
   
   Each URL directly maps to a resource or a collection of resources, enabling easy access and management.

2. **Uniform Interface**  
   Uniform Interface is a key constraint of REST that simplifies the architecture by having a consistent and standard way of interacting with resources. This includes using standard HTTP methods and status codes.

   - **HTTP Methods:** The API uses standard HTTP methods to interact with resources:
     - `GET` is used to retrieve resources. Examples:
       - `/api/auth/users` to get all users.
       - `/api/channels/:channelId` to get details of a specific channel.
     - `POST` is used to create new resources. Examples:
       - `/api/auth/users` to register a new user.
       - `/api/channels` to create a new channel.
     - `PUT` is used to update existing resources. Example:
       - `/api/channels/:channelId` to update channel details.
     - `DELETE` is used to remove resources. Examples:
       - `/api/auth/users/:userId` to delete a user.
       - `/api/messages/:messageId` to delete a message.
   
   - **Consistent Responses:** The API returns standard HTTP status codes for different outcomes:
     - `200 OK` - Request succeeded.
     - `201 Created` - Resource successfully created.
     - `400 Bad Request` - The request could not be understood or was missing required parameters.
     - `404 Not Found` - Resource was not found.
     - `500 Internal Server Error` - An error occurred on the server.

</details>

<details>
<summary>:bookmark_tabs:&nbsp;&nbsp;<strong>Statelessness and Authentication</strong></summary>

**Statelessness**  
Statelessness is a core principle of REST that dictates that each request from a client to the server must contain all the necessary information to understand and process the request. The server does not retain any client-specific information between requests.

- **Principle:** Every request is self-contained and independent. The server does not store any session information about the client.
- **Implementation:** The API uses JWT (JSON Web Tokens) to handle user authentication. Each request that requires authentication must include a JWT token in the Authorization header.

**Authentication Using JWT**  
JSON Web Tokens (JWT) are used to authenticate users and protect API endpoints. Here’s how the authentication process works:

1. **Logging In and Receiving a JWT Token**

   - **Endpoint:** `/api/auth/login`
   - **Method:** `POST`
   - **Description:** Authenticates a user and provides a JWT token upon successful login.
   - **Request Body:**

     ```json
     {
       "email": "user@example.com",
       "password": "userpassword"
     }
     ```

   - **Responses:**
     - `200 OK` - Successfully authenticated. The response includes the JWT token.
     - `401 Unauthorized` - Authentication failed. Invalid email or password.
   
   - **Example Response:**

     ```json
     {
       "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCJ1c...bU4yYzIyIiwiaWF0IjoxNjEyMzQ5NzY1LCJleHB...2F9F"
     }
     ```

2. **Using the Token for Authentication**

   - **Endpoints:** Protected routes such as `/api/channels`, `/api/messages`, etc.
   - **Method:** `GET`, `POST`, `PUT`, `DELETE`
   - **Process:**
     - **Include Token in Requests:** The client includes the JWT token in the Authorization header of the request.

       ```http
       Authorization: Bearer <your-jwt-token>
       ```

     - **Token Validation:** The server middleware (authMiddleware.js) validates the token and extracts user information.

       ```javascript
       const token = req.headers.authorization?.split(' ')[1];
       const decoded = jwt.verify(token, process.env.JWT_SECRET);
       ```

     - **Authentication:** If the token is valid and not expired, the server allows access to the requested resource. If invalid or expired, it returns a `401 Unauthorized` status.

     - **Token Expiration:** Tokens are set to expire after 1 hour. Requests with expired tokens result in a `401 Unauthorized` response, requiring re-authentication.

</details>

---

:pencil2: *Write your text here*

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 


