<div align="center">
<img alt="yet another better office hours bot" src="https://user-images.githubusercontent.com/60045212/201445286-9f7c769e-4b61-4bcd-b3d8-9de23a568f25.svg">
</div>

Updated on Jan. 6 2023

This page covers all the commands of base YABOB. For extension commands, see the [extension commands page](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Extension-Commands).

# Format

The following sections will describe each command/button with this format:

**Title**: Command name and arguments.

-   Arguments with a question mark are **optional**

**Access Level**: Which roles are required to use the command

**Throws**: Possible errors that YABOB can throw. These errors are expected to happen, and YABOB will reply back to the user with the error. YABOB will not modify any internal states if it rejects the command.

# Command List

## `/enqueue <queue_name?>`

Adds the user to the back of the queue. If the `queue_name` argument is not specified, the user will be enqueued to the queue where they used the command if a `#queue` channel exists in its parent category.

### Access Level

Anyone.

### Throws

`CommandParseError`

-   If the specified `queue_name` argument is not a valid queue channel.
-   If the command is used in a channel with no parent category or the category does not have a `#queue` channel.

`QueueError`

-   If the student is already in the queue.

### Example Usage

```bash
/enqueue ECS32A
/enqueue # left blank, YABOB will check if the current category has a queue channel
```

## `/leave <queue_name?>`

Removes the user from a queue. If the `queue_name` argument is not specified, the user will be removed from the queue where they used the command if a `#queue` channel exists in its parent category.

### Access Level

Everyone.

### Throws

`CommandParseError`

-   If the specified `queue_name` argument is not a valid queue channel.
-   If the command is used in a channel with no parent category or the category does not have a `#queue` channel.

`QueueError`

-   If the student is not in the queue.

### Example Usage

```bash
/leave ECS32A
/leave # left blank, YABOB will check if the current category has a queue channel
```

## `/list-helpers`

Lists all the helpers that are currently helping

### Access Level

Anyone.

### Throws

Nothing. If there is nobody helping, YABOB will say there's no-one helping.

### Example Usage

```bash
/list_helpers
```

## `/start <mute_notif?>`

Opens all the queues that the user has a role for and start helping students.

Option `mute_notif`: If set to true, opening the queue will NOT notify the students who have signed up for notifications and the notification group will not be cleared.

### Access Level

Staff or Bot Admin.

### Throws

`CommandParseError`

-   If the user does not have the Staff or Bot Admin role.

`ServerError`

-   If the helper is already helping.

### Example Usage

```bash
/start # notifies everyone in the notif group
/start mute_notif=True # none of the students will be notified
```

## `/stop`

Closes the office-hour queues and stop students from entering the queue.

-   Students that were in the queue before closing will remain in the queue for the next office hour session.

### Access Level

Staff or Bot Admin.

### Throws

`CommandParseError`

-   If the user does not have the Staff or Bot Admin role.

`ServerError`

-   If the helper is not currently helping.

### Example Usage

```bash
/stop
```

## `/announce <message> <queue_name?>`

Sends a message to all of the students in all the queues that the helper is approved to help for. If `queue_name` is specified, YABOB will send the message to that queue only.

### Access Level

Staff or Bot Admin.

### Throws

`CommandParseError`

-   If the user does not have the Staff or Bot Admin role.
-   If the specified queue category does not have a `#queue` channel.
-   If the announcement is longer than 4096 characters. This limit comes from discord's api.

### Example Usage

```bash
/announce "We are having pizza tonight!"
/announce "We are having pizza tonight!" ECS32A
```

## `/pause`

Marks the user as a helper who has temporarily stopped accepting new students.

![pause](https://user-images.githubusercontent.com/60045212/211220914-9a5de922-f5a0-48da-80b0-a8280f247dc3.gif)


### Access Level

Staff, Bot Admin

### Throws

`CommandParseError`

-   If the user does not have the Staff or Bot Admin role.

`ServerError`

-   If the user is not currently helping
-   If the user is already a paused helper

### Note

If all the helpers of a queue have used `/pause`, this queue will enter the `PAUSED` state that will stop students from joining the queue. Helpers of a `PAUSED` queue can still dequeue students.

-   The queue embed of a `PAUSED` queue will have a yellow embed instead of an aqua embed.

## `/resume`

Exits the `paused` state.

### Access Level

Staff, Bot Admin

### Throws

`CommandParseError`

-   If the user does not have the Staff or Bot Admin role.

`ServerError`

-   If the user is not currently helping
-   If the user is not a `paused` helper

## `/clear <queue_name>`

Clears the specified queue.

### Access Level

Staff or Bot Admin.

### Throws

`CommandParseError`

-   If the user does not have the Staff or Bot Admin role.
-   If the specified queue category does not have a `#queue` channel.

`ServerError`

-   If there is no student in any of the queues

### Example Usage

```bash
/clear ECS32A
```

## `/clear_all`

Clears all queues on this server

### Access Level

Staff or Bot Admin.

### Throws

`CommandParseError`

-   If the user does not have the Staff or Bot Admin role.
-   If the specified queue category does not have a `#queue` channel.

`ServerError`

-   If there is no student in any of the queues

### Example Usage

```bash
/clear_all
```

## `/cleanup_queue <queue_name>`

Debug feature. If the embeds in a queue were accidentally deleted, this command will ask the queue to perform a clean render.

### Access Level

Bot Admin.

### Throws

`CommandParseError`

-   If the user does not have the Bot Admin role.
-   If the specified queue category does not have a `#queue` channel.

### Example Usage

```bash
/cleanup_queue ECS32A
```

## `/cleanup_all`

Same as `/cleanup_queue` but affects all the queues.

### Access Level

Bot Admin.

### Throws

`CommandParseError`

-   If the user does not have the Bot Admin role.
-   If the specified queue category does not have a `#queue` channel.

## `/cleanup_help_channels`

Debug feature. If the embeds in a the help channels were accidentally deleted, this command will re-send all the help channel embeds.

### Access Level

Bot Admin.

### Throws

`CommandParseError`

-   If the user does not have the Bot Admin role.

### Example Usage

```bash
/cleanup_help_channels
```

## `/queue <add | remove> <queue_name>`

This command has 2 sub-commands.

`/queue add <queue_name>`

-   Creates a new category with the name entered in `queue_name` and creates the #queue and #chat text channels within it.

`/queue remove <queue_name>`

-   Deletes an existing category with the name entered in `queue_name` and all the channels within it.

### Access Level

Bot Admin.

### Throws

`CommandParseError`

-   If the user does not have the Bot Admin role.
-   If a queue with the same name already exists when using `/queue add`
-   If `/queue remove` was invoked in the queue category that the user wants to delete. YABOB will prompt the user to use the command in another text channel.

### Example Usage

```bash
/queue add ECS32A
/queue remove ECS32B
```

## `/set_after_session_msg`

Sets the message to send to students after they leave the voice channel after receiving help. This particular command will show a form to collect the message and has a limit of 4096 characters.

## `/serious_mode on`, `/serious_mode off`

Removes/Enables all emotions and the hidden cat from the queues

### Access Level

Bot Admin.

### Throws

`CommandParseError`

-   If the user does not have the Bot Admin role.

## `/set_queue_auto_clear`

Lets the queues clear everyone after a certain amount of time. This command will show a modal asking for the number of hours and minutes to wait before clearing the queue. After enabling this feature, when the queue closes, the timer will be started and a countdown will be shown in the queue embed.

### Access Level

Bot Admin.

### Throws

`CommandParseError`

-   If the inputs are not valid integers.

## `/settings`

Brings up the settings menu. See more details in the [Configuration Guide](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Configure-YABOB-Settings-For-Your-Server).

### Access Level

Bot Admin.

## `/create_offices <category_name> <office_name> <number_of_offices>`

Batch creates voice channels with pre-configured permissions. As of 4.3, voice channels created with this command only allows Bot Admin and Staff to have direct access to the channels. Students can see and join the channels only when they are dequeued.

## Options

`category_name`: The name of the category that holds all the voice channels.

`office_name`: The prefix of each voice channel.

`number_of_offices`: How many channels to create

### Access Level

Bot Admin.

### Throws

`CommandParseError`

-   If the inputs of `category_name` or `office_name` are not valid discord channel names.

-   If the input of `number_of_offices` is not a valid integer

### Example
```bash
/create_offices "Offices Hour Voice Channels" "office" 5
```
creates the following:

<img width="225" alt="Screenshot 2023-01-06 at 7 37 57 PM" src="https://user-images.githubusercontent.com/60045212/211129591-fdc19d53-d493-4fa1-9ba4-bb22fd5665e5.png">

# Button List

## `[Join]`

Placed below the queue embed. Enqueues the user on button click.

### Access Level

Anyone.

### Throws

`CommandParseError`

-   If the `#queue` channel does not have a parent category.

`QueueError`

-   If the student is already in the queue.

## `[Leave]`

Placed below the queue embed. Removes the user from the queue on button click.

### Access Level

Anyone.

### Throws

`CommandParseError`

-   If the `#queue` channel does not have a parent category.

`QueueError`

-   If the student not in the queue.

## `[Notify When Open]`

Adds the user to the notification group for that queue on button click. The user will be automatically removed from the notification group once the queue is open.

### Access Level

Anyone.

### Throws

`CommandParseError`

-   If the `#queue` channel does not have a parent category.

`QueueError`

-   If the user is already in the notification group.

## `[Remove Notifications]`

Adds the user to the notification group for that queue on button click. The user will be automatically removed from the notification group once the queue is open.

### Access Level

Anyone.

### Throws

`CommandParseError`

-   If the `#queue` channel does not have a parent category.

`QueueError`

-   If the user is not in the notification group.
