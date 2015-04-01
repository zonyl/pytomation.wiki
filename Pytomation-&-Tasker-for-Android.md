# Requirements
- Tasker
- a Pytomation server

# Bare minimum

* To send device commands
  + Create a HTTP Post task 
    - Server:Port - http://[username]:[password]@[yourPytomationHost]:[port]
    - Path - /api/device/<devicename>
    - Data / File - command=<command>
    - Content Type - (leave blank)

* To get device status
  + Create a HTTP Get task
    - Server:Port - http://[username]:[password]@[yourPytomationHost]:[port]
    - Path - /api/device/<devicename>

* To use voice commands to devices
 1. Create a Get Voice
 2. Create a HTTP Post task 
    - Server:Port - http://[username]:[password]@[yourPytomationHost]:[port]
    - Path - /api/device/<devicename>
    - Data / File - command=%VOICE
    - Content Type - (leave blank)
