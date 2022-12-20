Starting with version 4.3, YABOB will post a `/settings` command to your sever as the entry point for all server related configurations such as:
- After session message: The message sent to the students after they finish receiving help
- Roles: Which roles should YABOB use as Bot Admin, Staff, and Student
- Queue Auto Clear: How long should YABOB wait until all closed queues will be automatically cleared
- Logging Channel: Which text channel should YABOB send logs to
- Auto Give Student Role: Whether to automatically give new members the @Student Role upon joining the server
- Calendar Settings: Which calendar should YABOB read from for the Upcoming Sessions Embed

# Server Roles
[Use Existing Roles] Use existing roles named the same as the missing roles. If not found, create new roles.

[Use Existing Roles (@everyone is Student)] Use the @everyone role for the Student role if missing

[Create New Roles] Create brand new roles for the missing roles

[Create New Roles (@everyone is Student)] Use the @everyone role for the Student role if missing

# Queue Auto Clear
This setting controls whether the queues will automatically clear themselves after closing.

[Set Auto Clear Time] Use the modal to put in the number of hours and minutes to wait before clearing a closed queue. For example, if auto clear is set to `9h 0min`, then after the queue becomes closed, everyone that's still in the queue will be cleared in 9 hours.
Queue channels will also display the timer:
<div align='center'>
<img width="383" alt="Screenshot 2022-12-19 at 5 18 19 PM" src="https://user-images.githubusercontent.com/60045212/208558810-367b51da-d425-486f-a216-8727901176bb.png">
</div>

# Logging Channel

This setting controls which channel should YABOB send logging messages to. The logs will look like the following:

<div align='center'>
<img width="488" alt="Screenshot 2022-12-19 at 11 16 29 PM" src="https://user-images.githubusercontent.com/60045212/208606091-8357e490-70d4-4abc-9da5-89cd6384bb6a.png">
</div>

# After Session Message
Work in progress

# Auto Give Student Role
Work in progress

# Calendar Settings
Work in progress

