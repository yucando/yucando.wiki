You can interface with Yucando programmatically through our REST API. The documentation is shown below. You will need to authenticate each request using either a username:password combination, or you will need to attach a TOKEN *jwt* to your request.

## Users

POST /user/register
Attempts to register the user. Takes the following parameters as a post argument.
- username (String) User's username
- password (String) User's plain-text string
- email (String) User's email address
- firstName (String) User's first name
- lastName (String) User's last name

POST /user/login
Returns a jwt token that is valid for 24 hours.

GET /user/jwt  
Returns a jwt token that is valid for 24 hours.

GET /user/jwt_is_valid
Returns true if authentication succeeded.

GET /user  
Returns all users if requested by an administrator

## Tasks

GET /task/id/:id  
Return task with specified Mongo ID

DELETE /task/  
Delete all tasks with Mongo ID

GET /task  
Return all tasks as JSON array

POST /task  
Create a new task, return created record in JSON array. The JSON payload may consist of the following:
- taskname (String) The name of your task.
- timeEstimate (Number Number of seconds estimated to complete the task.
- points (Number) Points awarded at completion of task.
- tags (Array of Strings) Tags for searching.
- notes (String) Notes associated with the task.
- due (Date) Date when the task is due.
- defer (Date) Task is invisible until defer date has passed.
- timeCreated (Date) Time at which the task was created. Defaults to current timestamp.
- timeUpdated (Date) Time at which the task was last updated. Defaults to current timestamp.
- timeCompleted (Date) Time at which the task was completed.
- repeat (Mixed) Repeat schema for task.
- project (String) Project to which this task belongs
- visibility (String) Visibility of task. Can be from a list of public (all can see), private (only you can see), members (only project members can see) and <group>, a group which you specify that has certain privileges.
- onComplete (Mixed) A trigger that is executed when you complete a task, such as notifying a friend by email.
- punches (Array) Time punches logged for the task.

Unless otherwise noted, all parameters are optional.

POST /task/:id  
Takes the same payload as POST /task, but just updates the task with ID :id.

POST /task/complete/:id  
Mark task identified by id as complete.

POST /task/uncomplete/:id
Mark task identified by id as incomplete.

## Feed

POST /feed  
Takes JSON with `{"message": your message}`. Stores the username and timestamp automatically.