# Requirements
- Tasker
- a Pytomation server

# Bare minimum

* To send device commands
 * Create a HTTP Post task 
  * Server:Port - http://[username]:[password]@[yourPytomationHost]:[port]
  * Path - /api/device/<devicename>
  * Data / File - command=<command>
  * Content Type - application/json

* To get device status
 * Create a HTTP Get task
  * Server:Port - http://[username]:[password]@[yourPytomationHost]:[port]
  * Path - /api/device/<devicename>