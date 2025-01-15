# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
---

<details>
  <summary>Overview</summary>

This client-side application is a messaging system built with **React**, designed to interact with a **RESTful API**. The system enables users to communicate across various channels by sending and receiving messages. The application features a simple, user-friendly interface that supports efficient and scalable interaction with chat channels.

The primary goals of this application are to provide an intuitive chat experience where users can:

- **Create channels** for different topics or groups.
- **Send messages** to channels in real-time.
- **Receive messages** from other users in the selected channels.
- **Clear chat history** for specific channels.
- **Delete channels** that are no longer needed.

The client-side app communicates with a RESTful API, which serves as the backend, handling the management of channels, messages, and user sessions. While the REST API is used for traditional **CRUD (Create, Read, Update, Delete)** operations.

---

## Goals of the Application

1. **Chat Communication**  
   Users can communicate across multiple channels.
   
2. **User-Friendly Channel Management**  
   Users can easily create, delete, and switch between channels to manage different conversations.

3. **Persistent Message Storage**  
   Messages are stored on the server and retrieved even when users leave and return to a channel.

4. **Dynamic Message History**  
   Users can clear a channel’s message history, providing a fresh slate for new conversations.

5. **Enriched Conversations with Third-Party APIs**  
   Users can enhance chat experiences by sending random jokes fetched from external APIs, making conversations more engaging.

---

## Why Users Would Like to Use This Application

- **Simple and Intuitive Interface**  
  The user interface is easy to navigate, allowing for quick channel creation, switching, and participation in conversations.

- **Messaging**  
  Messages are sent and received instantly, providing a smooth and engaging chat experience.

- **Channel Management**  
  Users can create channels for different purposes (e.g., work, hobbies, events), keeping conversations organized.

- **Customizable Chat Experience**  
  Users can clear chat history when needed or send fun messages like random jokes from external APIs.

- **No Setup Hassle**  
  The app requires no complex configurations, providing a seamless chat experience right out of the box.

---

## Functionality Provided by the RESTful API

### Channel Management

- **Create New Channels**  
  Users can create channels for specific conversations, such as teams or topics.

- **Delete Channels**  
  Users can delete channels they no longer need.

- **Fetch Channels**  
  Retrieve a list of available channels that users can join or interact with.

### Message Management

- **Send Messages**  
  Users can send messages to specific channels, which the API stores and broadcasts.

- **Receive Messages**  
  The API provides message history for channels, so users can view past conversations when joining.

- **Clear Chat History**  
  Users can clear the message history of a channel, starting a fresh conversation.

### Third-Party Integration

- **Fetch Random Jokes**  
  Integrates with a third-party joke API, allowing users to send random jokes to a channel for a more dynamic conversation.

### User Authentication and Session Management

- **Login/Signup**  
  The API provides user authentication endpoints for secure, personalized chat experiences.

- **Token-Based Authorization**  
  Sensitive actions like sending messages or managing channels are secured by token-based authorization, ensuring only authenticated users can perform these actions.

</details>


---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---
https://ibb.co/0JHvScp
https://ibb.co/dfWPYKZ
https://ibb.co/r5yYC3s

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

https://coral-dasya-76.tiiny.site/

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---
https://ibb.co/rQV8k3P
https://ibb.co/DKmx1D3
https://ibb.co/YfcHWzQ
https://ibb.co/BNtqzyY
https://ibb.co/bmDLG2r

---


# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

<details>
  <summary>Email Notification Service (Welcome Email)</summary>

## Overview

The **Email Notification Service**, implemented using **Nodemailer**, sends a personalized welcome email to users after their first login. This service enhances user engagement, provides onboarding information, and confirms successful login.

---

## Goals

1. **User Engagement**  
   Welcome users with a friendly, personalized email.

2. **Onboarding**  
   Provide key app features and tips to help users get started.

3. **Login Confirmation**  
   Assure users that their login was successful with an email notification.

---

## Service Interaction with API & Client

1. **Login Trigger**  
   When a user logs in, the API verifies their credentials.

2. **Email Service Call**  
   After successful login, the API calls the Email Notification Service.

3. **Email Sent**  
   The service uses **Nodemailer** to send the welcome email asynchronously, ensuring a smooth user experience without delay in the main application.

---

## Use Case

Upon the first login, users receive a welcome email that includes:

- Key app information.
- Tips for getting started.
- Confirmation of successful login.

This auxiliary service enhances the overall user experience by offloading the email-sending process from the main API, allowing for more efficient application performance.



</details>

<details>
<summary> Message Archiving Service </summary>

The **Message Archiving Service** is a helpful tool designed to automatically clean up our chat database. By archiving old messages, it ensures better performance, optimized storage, and secure data management. 

---

## How It Works

The service moves messages older than **15 messages per chat** to a separate storage area within our **MongoDB database**. This keeps our main database tidy and improves message retrieval speeds.

---

## Key Goals

1. **Keep the database clean**  
   Prevent clutter by removing old messages from the active database.

2. **Improve performance**  
   A smaller active database ensures faster message retrieval for everyone.

3. **Keep data safe**  
   Archived messages are securely stored for future reference or legal requirements.

4. **Optimize storage**  
   By separating active and archived messages, we manage storage more effectively.

---

## Features

- **Automated Archiving**  
  Runs automatically at regular intervals to identify and archive old messages.

- **Manual Triggering**  
  Allows manual activation for specific chats or during busy times.

- **Integration with Main API**  
  Communicates with the main API to identify and move the appropriate messages seamlessly.

---

## Benefits

- Improved performance and user experience.  
- Efficient storage management.  
- Secure and organized long-term message retention.  
- Easy retrieval and analysis of archived data.  

---

This service runs smoothly in the background, ensuring our chat database remains efficient and reliable for everyone.

</details>

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

https://ibb.co/PT8kD2H

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---

### Acknowledgments
This document was refined and formatted with the assistance of OpenAI's ChatGPT. ChatGPT provided suggestions on language, formatting, and clarity.


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 