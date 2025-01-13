# Project Title: Live Chat Application

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Project Overview</strong>
</summary>

<bloquote>
We will create an instant messaging app with the help of REST APIs which will ensure smooth communication between different users. For the complete implementation, we will utilize the Node JS, Express JS for backend and React JS for front-end designing. Moreover, for storing the user messages and relevant data, we will use the MongoDB database system. Below are some essential features for this application:

</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---
# API Overview

<details>
  <summary>Click to expand</summary>

The **Messaging Web API** provides functionalities for managing messages within various channels, enabling users to communicate and share information effectively. It allows users to create channels, send messages, retrieve messages, and manage channels through CRUD operations.

---

## Main Functionalities

1. **Channel Management**  
   Create, retrieve, update, and delete channels for organizing conversations.

2. **Message Handling**  
   Send and fetch messages within specific channels, facilitating real-time communication.

3. **User Authentication**  
   Ensure secure access to messaging features, protecting user data and interactions.

---

## Larger Architecture Context

This Messaging Web API could serve as a critical component of a collaborative workspace application, integrating with various services, including:

- **User Management**: Handles user credentials and profiles.
- **Notifications**: Alerts users of new messages or updates.
- **Analytics**: Tracks usage patterns within channels for insights.

In this ecosystem, the Messaging API acts as the communication backbone, allowing different parts of the application to access and interact with messaging functionalities without having to manage the complexities of message storage and retrieval directly.

</details>


---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

# Main Concepts for the Messaging Web API

<details>
  <summary>Click to expand</summary>

## User
- Represents individuals interacting with the system.
- Each user has a profile with basic information (username, email) and can send and receive messages.

---

## Channel
- A space for message exchange, characterized by a name, description, and a list of users.
- Channels may contain multiple messages and can be created or joined by users.

---

## Message
- The content shared within a channel, including details like the sender, content, timestamp, and associated channel.
- Messages can be sent, retrieved, and deleted.

---

## Thread (optional)
- A grouping of messages within a channel, enabling organized discussions around specific topics.

---

## Relationships Among Concepts

1. **Users and Channels**  
   - Users can create or join channels, where communication occurs among members.

2. **Channels and Messages**  
   - Channels can contain multiple messages sent by users.

3. **Messages and Threads (if implemented)**  
   - Threads group messages, allowing focused discussions within a channel.

4. **Users and Messages**  
   - Each message is linked to the user who sent it, enabling users to retrieve their messages and those from others in the channel.

</details>

https://ibb.co/r0YfxLd
---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

# Client: Messaging Application

<details>
  <summary>Click to expand</summary>

## Functionality
The **Messaging Application** is a client-side tool that enables users to interact with the messaging system by sending and receiving messages in real-time within various channels.

---

## Usage of the Web API

1. **User Authentication**  
   - The client uses the API's authentication endpoints to allow users to register and log in.
   - It sends user credentials to the API and receives a token for subsequent requests.

2. **Channel Management**  
   - The application interacts with the API to create new channels and retrieve a list of existing channels.
   - Users can join or leave channels through API calls.

3. **Message Handling**  
   - Users can send messages to specific channels by invoking the appropriate API endpoints, which handle the storage and retrieval of messages.
   - The client periodically polls the API to fetch new messages in real-time.

4. **User Profiles**  
   - The client retrieves and displays user profile information using API calls to enhance user interaction and experience.

</details>




## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



# Resembling API: Slack API

<details>
  <summary>Click to expand</summary>

## Functionality Provided by the Slack API
The **Slack API** enables real-time communication and collaboration in a workspace, offering core functionalities such as:

1. **Messaging**  
   - Send, receive, and manage messages in public and private channels, including support for rich formatting and threading.

2. **Channel Management**  
   - Create, archive, and manage channels, with options to list and access details of all channels.

3. **User Management**  
   - Authenticate users, access profiles, and track user presence (online/offline).

4. **Real-time Events**  
   - Use WebSocket connections for real-time updates on messages and user activity.

5. **File Sharing**  
   - Upload, share, and manage files within messages and channels.

6. **Search**  
   - Find messages, files, and users across the workspace.

---

## API Classification
The **Slack API** is classified as a **CRUD REST API** because it focuses on resources (channels, messages, users) that can be created, read, updated, and deleted using standard HTTP methods. It also maintains stateless interactions and communicates primarily through **JSON**.

---

## Example Client: Slack Desktop Application
The **Slack desktop application** is a client for the Slack API, providing a graphical interface for users to:

- **Messaging**: Engage in real-time conversations and manage notifications.
- **Channel Interaction**: Create channels, view history, and search messages.
- **User Management**: Update profiles and check user presence.

</details>

### Acknowledgments
This document was refined and formatted with the assistance of OpenAI's ChatGPT. ChatGPT provided suggestions on language, formatting, and clarity.