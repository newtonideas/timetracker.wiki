Entity 1: User
Attributes: id, name, email, password, company, phone, (other contact data), profilePicture, timeCreated
Relations: projects, responsibleTasks, workingTasks, timeLogs

Entity 2: Project
Attributes: id, name, timeCreated
Relations: users, tasks, timelogs

Entity 3: Task
Attributes: id, projectId, name, description, status, priority, timeCreated,
Relations: responsibleUser, workingUser, timelogs, project

Entity 4: Timelog
Attributes: id, project_id, user_id, task_id, start_on, finish_on, effort, title
Relations: user, project

***

Now the REST API itself

## AUTH API

**URL:** /user/accessToken	

**VERB:** POST

**Functionality/Notes:** 	

Request:
{
  "username": "my username",
  "password": "my password"
}

Response:
{
  "accessToken": "RANDOMSTRING"
}

***

Each other API request shall contain "X-Access-Token" header.

If token is missing or has expired the API will return HTTP 401 (Unauthorized).

***

## USERS API

**URL:** /users	

**VERB:** GET

**Functionality/Notes:**
***


**URL:** /users/:id

**VERB:** GET

**Functionality/Notes:**
***


**URL:** /users/?filter[where][username][regexp]=:term/i

**VERB:** GET

**Functionality/Notes:** Search for for users by username
***


**URL:** /users

**VERB:** POST

**Functionality/Notes:** 
***


**URL:** /users/:id	

**VERB:** PUT

**Functionality/Notes:** 
***


**URL:** /users/:id	

**VERB:** DELETE	

**Functionality/Notes:** 
***


**URL:** /project/:projectId/users

**VERB:** GET

**Functionality/Notes:** Get users from certain project
***

## PROJECTS API

**URL:** /projects

**VERB:** GET

**Functionality/Notes:** 
***


**URL:** /projects/:projectId

**VERB:** GET

**Functionality/Notes:** 
***


**URL:** /projects/?filter[where][name][regexp]=:term/i	

**VERB:** GET

**Functionality/Notes:** Search for projects by name

***

**URL:** /projects

**VERB:** POST

**Functionality/Notes:** 
***


**URL:** /projects/:projectId

**VERB:** POST

**Functionality/Notes:** 
***

**URL:** /projects/:projectId

**VERB:** DELETE

**Functionality/Notes:** 
***

## TASKS API

**URL:** projects/:projectId/tasks

**VERB:** GET

**Functionality/Notes:** Here and further seems like any filtering (e.g. by user or status) is done clientside, so just request everything
***


**URL:** projects/:projectId/tasks/:id

**VERB:** GET

**Functionality/Notes:** 
***


**URL:** projects/:projectId/tasks/?filter[where][name][regexp]=:term/i

**VERB:** GET

**Functionality/Notes:** Search for tasks by name

***

**URL:** projects/:projectId/tasks

**VERB:** POST

**Functionality/Notes:** 
***


**URL:** projects/:projectId/tasks/:id

**VERB:** PUT

**Functionality/Notes:** 
***

**URL:** projects/:projectId/tasks/:id

**VERB:** DELETE

**Functionality/Notes:** 
***

## TIMELOGS API

**URL:** projects/:projectId/timelogs

**VERB:** GET

**Functionality/Notes:** 
***


**URL:** projects/:projectId/timelogs/:id

**VERB:** GET

**Functionality/Notes:** 
***


**URL:** projects/:projectId/timelogs

**VERB:** POST

**Functionality/Notes:** 

***

**URL:** projects/:projectId/timelogs/:id

**VERB:** PUT

**Functionality/Notes:** 
***


**URL:** projects/:projectId/timelogs/:id

**VERB:** DELETE

**Functionality/Notes:** 
***

**URL:** projects/:projectId/tasks/:id

**VERB:** DELETE

**Functionality/Notes:** 
***
## JSON objects

The fields are essentially the same as the normal Attributes, except for User



**User**

{

"id": String

"name": String

"token": String

"company": String

"phone": String

"profilePicture": String (the link to the picture either on the server or on the Internet)

"dateCreated": Date

}



**Project**

{

"id": String

"name": String



"timeCreated": Date

}



**Task**

{

"id": String

"projectId": String

"name": String

"description": String

"priority": String

"status": String

"timeCreated": Date

}



**Timelog**

{

"id": String

"user_id": String

"project_id": String

"task_id": String

"effort": Number

"start_on": Date

"finish_on": Date

"title": String

}

***

## Analysis of the REST API

## Proxy (Server side)

**Request Type:** GET

**Data:** Projects

**Data type:** Array

**Comments:** 

**Values/Parameters:** UserID

***

**Request Type:** GET

**Data:** Tasks

**Data type:** Array

**Comments:** 

**Values/Parameters:** ProjectID, UserID

***

**Request Type:** POST

**Data:** Start Time

**Data type:** 

**Comments:** Time, we captured with app

**Values/Parameters:** Task ID, Time
***

**Request Type:** POST

**Data:** End Time

**Data type:** 

**Comments:** Time, we captured with app

**Values/Parameters:** Task ID, Time
***

**Request Type:** POST

**Data:** Password

**Data type:** String

**Comments:** 

**Values/Parameters:** 
***

**Request Type:** POST

**Data:** Login

**Data type:** String

**Comments:** 

**Values/Parameters:** 
***

**Request Type:** GET

**Data:** Task Time

**Data type:** 

**Comments:** Time, that user can spend on task

**Values/Parameters:** Task ID
***