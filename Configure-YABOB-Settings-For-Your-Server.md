<div align='center'>
<img src='https://user-images.githubusercontent.com/60045212/209428525-35e8421f-fc53-4665-8d01-236f54d9e6b7.svg'/>
</div>


Starting with version 4.3, YABOB will post a `/settings` command to your sever as the entry point for all server related configurations such as:

-   [After session message](#after-session-message): The message sent to the students after they finish receiving help
-   [Roles](#server-roles): Which roles should YABOB use as Bot Admin, Staff, and Student
-   [Queue Auto Clear](#queue-auto-clear): How long should YABOB wait until all closed queues will be automatically cleared
-   [Logging Channel](#logging-channel): Which text channel should YABOB send logs to
-   [Auto Give Student Role](#auto-give-student-role): Whether to automatically give new members the @Student Role upon joining the server
-   [Calendar Settings](#calendar-settings): Which calendar should YABOB read from for the Upcoming Sessions Embed

# Server Roles

YABOB needs to know which roles to interpret at `Bot Admin`, `Staff`, and `Student` to enforce the access levels of all the commands. This setting controls which role will be used.

## Options

### Use Existing Roles

Use existing roles named the same as the missing roles. If not found, create new roles.

### Use Existing Roles (@everyone is Student)

Same as [Use Existing Roles](#use-existing-roles), but use the @everyone role for the Student role if missing

### Create New Roles

Create brand new roles for the missing roles.

**⚠ Warning ⚠** If roles named Bot Admin, Staff, or Student already exist, duplicate roles will be created.

### Create New Roles (@everyone is Student)

Same as [Create New Roles](#create-new-roles), but use the @everyone role for the Student role if missing

### `/set_roles` Command

For more granular control, use the `/set_roles` command to individually configure the roles.

# Queue Auto Clear

This setting controls whether the queues will automatically clear themselves after closing.

## Options

### Set Auto Clear Time

Use the modal to put in the number of hours and minutes to wait before clearing a closed queue. For example, if auto clear is set to `9h 0min`, then after the queue becomes closed, everyone that's still in the queue will be cleared in 9 hours.
Queue channels will also display the timer:

<div align='center'>
<img width="383" alt="Screenshot 2022-12-19 at 5 18 19 PM" src="https://user-images.githubusercontent.com/60045212/208558810-367b51da-d425-486f-a216-8727901176bb.png">
</div>

# Logging Channel

This setting controls which channel should YABOB send logging messages to. The logs will look like the following:

<div align='center'>
<img width="488" alt="Screenshot 2022-12-19 at 11 16 29 PM" src="https://user-images.githubusercontent.com/60045212/208606091-8357e490-70d4-4abc-9da5-89cd6384bb6a.png">
</div>

All command usages, button presses, and errors will be sent to this channel.

# After Session Message

Sometimes it could be useful to automatically send a message to the students after they finish receiving help, such as asking for feedbacks. Here's an example message:

<div align='center'>
<img width="533" alt="Screenshot 2022-12-24 at 12 43 00 AM" src="https://user-images.githubusercontent.com/60045212/209428485-94e515e2-9c21-415d-bb2c-387b536c42d8.png">
</div>

## Options
### Set After Session Message
Use the modal to input the after session message. All discord markdown syntax is supported. You can check which markdown rules are supported on discord [here](https://gist.github.com/matthewzring/9f7bbfd102003963f9be7dbcf7d40e51)

# Auto Give Student Role

Manually assigning the student role to new members could be tedious. This setting configures whether YABOB should automatically give the student role to new members.

# Calendar Settings

Work in progress

# Help Topic Prompt

Work in progress

# Serious Mode

Work in progress

# Google Sheet Settings

Work in progress


