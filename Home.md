# Live Chat Application

## Description

We will create an instant messaging app with the help of REST APIs, ensuring smooth communication between different users. The complete implementation will utilize Node.js and Express.js for the backend and React.js for front-end designing. MongoDB will be used for storing user messages and relevant data.

## Essential Features

### User Authentication and Authorization:

- Allow users to create accounts and log in securely.
- Implement token-based authentication to secure API endpoints.
- Manage user state in the React app and store information about the logged-in user.

### User Profiles:

- Enable users to create and update their profiles.
- Include features like profile pictures and status messages.

### User Friend List:

- Allow users to add friends and manage their contacts.
- Implement friend requests and notifications.

### Messaging:

- Real-time messaging between users.
- Store and forward messages for users who are temporarily offline.
- Fetch and display messages associated with the logged-in user.
- Support for multimedia messages (images, videos, etc.).
- Message status indicators (delivered, read, etc.).

### Message History:

- Provide a chat history for users to review previous conversations.
- Implement pagination or infinite scrolling for long chat histories.

### Backend & Database Storage:

- Utilize a database (e.g., MongoDB, MySQL) to store user information and messages instead of in-memory storage.
- Implement a GET endpoint for retrieving messages of a specific channel from the database.
- Implement a POST endpoint for submitting new messages to a channel.

### Responsive Design:

- Use React to create the single-page application.
- Ensure the app is usable across various devices and screen sizes.

## Technologies Used

- **Backend:** Node.js, Express.js
- **Frontend:** React.js
- **Database:** MongoDB

Feel free to contribute or provide feedback!