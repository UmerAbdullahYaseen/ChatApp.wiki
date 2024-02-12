# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
Basically, we used the **MongoDB Database** and followed the **Model-View-Controller (MVC)** software architecture to implement the chat application. We created different models, views, and controllers in this architecture to handle all functionalities of our application based on APIs. We developed three schemas for each main functionality, which contain different attributes.
</bloquote>

<strong>In this section you should aim for a high-quality, small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Description</strong>
</summary>

<bloquote>
For the second submission, we created the database for our real-time chat application. By using the MongoDB database, we established a connection with express.js and node.js. We followed the **Model-View-Controller (MVC)** software architectural pattern. We divided the application structure into three interconnected components:

### **Model:** 
It mainly manages the data, logic, and rules of the application domain. We created three different models for each component of our application to store information for all communication channels, users, and their messages. It interacts with the database to retrieve data, manipulate it, and respond to user requests for information about its state.
In each model, we have created **three** different **schemas**. 

* **user** model: we defined username, email, password, isUserOnline, and timestamp attributes with different data types and validations.
* **messagesInChannel** model: we defined content and timestamp attributes with different data types.
* **channelListModel**: we defined name, description, createdBy, members, and timestamp attributes with different data types and validations for channel schema.

Besides, we also established a **relationship **between the user and channel schemas.

### **Routes/View:**
This layer is responsible for presenting the data to the user through the web interface and handling all user interactions with the system. Similar to the model, we created three different routes for user information, its communication channels, and all related messages to these channels. In addition, the views will also send user input and actions back to the Controller for processing.

### **Controller:** 
Finally, the Controller acts as the middle layer between the model and the view in the software application. It is responsible for receiving user input and requests from the view or routes, processing this information, interacting with the model to perform any necessary actions or retrieve data, and then updating the route with the actual results. For this, we also developed three main controllers for handling real-time user communication.


Each model has its own schema defined using Mongoose with appropriate data types, validations, and references to other models where necessary.

## User Model:

* userId (primary key): String, unique identifier for each user.
* username: String, name chosen by the user for identification.
* email: String, email address of the user.
* password: String, password chosen by the user for authentication.
* isUserOnline: Boolean, indicates whether the user is currently online.
* resetPasswordToken: String, token used for resetting the user's password.
* resetPasswordExpires: Date, timestamp when the password reset token expires.
* timestamp: Date, timestamp indicating when the user record was created.

## Channel Model / channelListModel:

* channelId (primary key): String, unique identifier for each channel.
* name: String, name of the channel.
* description: String, description of the channel.
* createdBy (foreign key): String, references the userId of the user who created the channel.
* timestamp: Date, timestamp indicating when the channel was created.

## Message Model / messagesInChannel:

* messageId (primary key): String, unique identifier for each message.
* channelId (foreign key): String, references the channelId of the channel to which the message belongs.
* userId (foreign key): String, references the userId of the user who sent the message.
* content: String, content of the message.
* timestamp: Date, timestamp indicating when the message was sent.

## Relationship

* **User-Channel Relationship:** One-to-Many (One user can create multiple channels, but each channel is created by one user). Both of these models will establish a relationship through an intermediate table named **UserChannel**, which has userId and channelId as foreign keys.
* **User-Message Relationship:** One-to-Many (One user can send multiple messages, but each message is sent by one user).
* **Channel-Message Relationship:** One-to-Many (One channel can contain multiple messages, but each message belongs to one channel).
</bloquote>

</details>


<details>
<bloquote>

You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Tables</strong>
</summary>

<bloquote>

## User Table

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|---------|---------|----------------|---------------|--------------------|----------|
| userId | ObjectId | MongoDB ObjectId | Unique identifier for each user | Unique | Primary Key |
| username | String | Any string | User's chosen username | NOT NULL, Unique, 3>= length <= 30 |
| email | String | Valid email addresses | User's email address | NOT NULL, Unique |
| password | String | Encrypted password | User's password | NOT NULL, 6>= length <= 100 |
| isUserOnline | Boolean | true/false | Indicates whether the user is currently online | Default: false |
| timestamp | Date | Date/time | Date/time of user creation | Default: Current date/time |


## Message Table

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|---------|---------|----------------|---------------|--------------------|----------|
| messageId | ObjectId | MongoDB ObjectId | Unique identifier for each user | Unique | Primary Key |
| channelId | String | Reference to Channel Table | ID of the channel the message belongs to | NOT NULL | Foreign Key (Channel Table) |
| userId | String | Reference to User Table | ID of the user who sent the message | NOT NULL | | Foreign Key (User Table) |
| content | String | Any String | Content of the message | NOT NULL |
| timestamp | Date | Date/time | Date/time of user creation | Default: Current date/time |


## Channel Table

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|---------|---------|----------------|---------------|--------------------|----------|
| channelId | ObjectId | MongoDB ObjectId | Unique identifier for each channel | Unique | Primary Key |
| name | String | Any string | Name of the channel | NOT NULL |
| description | String | Any string | Description of the channel | NOT NULL |
| creaedBy | ObjectId | Reference to User Table | ID of the user who created the channel | NOT NULL |
| memebrs | Array of ObjectId | Reference to User Table | IDs of users who are members of the channel | 
| timestamp | Date | Date/time | Date/time of user creation | Default: Current date/time |

</bloquote>

</details>

## Diagram

ChatApp-ERD (https://drive.google.com/file/d/16OnWF4fXCKIwfJZ1ay61TMdvvi9gM3e9/view?usp=drive_link)


---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 