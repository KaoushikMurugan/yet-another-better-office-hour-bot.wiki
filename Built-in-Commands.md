
<div align="center">
<img width="800" alt="Screen Shot 2022-09-03 at 5 45 45 PM" src="https://user-images.githubusercontent.com/60045212/188292421-e3301ba5-fdf9-4d1c-a8f4-c985ee04e614.png">
</div>


Written on Sep. 3, 2022

# Format

The following sections will describe each command/button with this format:

Title: Command name and arguments.

- Arguments with a question mark are optional

Access Level: Which roles are required to use the command

Throws: Possible errors that YABOB can throw. YABOB will replay with the error and do nothing if it rejects the command.

# Command List

## `/enqueue <queue_name?>`

Adds the user to the back of the queue. If the `queue_name` argument is not specified, the user will be enqueued to the queue where they used the command if a `#queue` channel exists.

### Access Level

Anyone with a verified email.

### Throws

`CommandParseError`

- If the specified `queue_name` argument is not a valid queue channel.
- If the user does not have a verified email.

### Example Usage

```bash
/enqueue ECS32A
/enqueue # left blank, so YABOB will check if the current category has a queue channel
```

## `/leave <queue_name?>`

Removes the user from a queue. If the `queue_name` argument is not specified, the user will be removed from the queue where they used the command if a `#queue` channel exists.

### Access Level

Anyone with a verified email.

### Throws

`QueueError` If the student is not in the queue.

`CommandParseError` If the specified category or the current category doesn't have a `#queue` channel.

### Example Usage

```bash
/leave ECS32A
/leave # left blank, so YABOB will check if the current category has a queue channel
```

## `/list-helpers`

Lists all the helpers that are currently helping

### Access Level

Anyone with a verified email.

### Throws

Nothing. If there is nobody helping, YABOB will say there's no-one.

### Example Usage

```bash
/list_helpers
```

## `/start <mute_notif?>`

Open all the queues that the user has a role for and start helping students.

Option `mute_notif`: If set to true, opening the queue will not notify the students who have signed up for notifications.

### Access Level

Staff or Bot Admin.

### Throws

`ServerError`

- If the helper is already helping.

`CommandParseError`

- If the user does not have the Staff or Bot Admin role.

### Example Usage

```bash
/start
/start mute_notif=True
```

## `/stop`

Close the office-hour queues and stop students from entering the queue.

- Students that were in the queue before closing will still be registered for OH and be in the queue for the next OH.

### Access Level

Staff or Bot Admin.

### Throws

`ServerError`

- If the helper is not currently helping.

`CommandParseError`

- If the user does not have the Staff or Bot Admin role.

### Example Usage

```bash
/stop
```

## `/announce <message> <queue_name?>`

Sends a message to all of the students in all the queues that the helper is approved to help for. If `queue_name` is specified, send the message to that queue only.

### Access Level

Staff or Bot Admin.

### Throws

`CommandParseError`

- If the user does not have the Staff or Bot Admin role.
- If the specified queue category does not have a `#queue` channel.

### Example Usage

```bash
/announce "We are having pizza tonight!" 
/announce "We are having pizza tonight!" ECS32A
```

## `/clear <queue_name>`

Clears the specified queue.

### Access Level

Staff or Bot Admin.

### Throws

`CommandParseError`

- If the user does not have the Staff or Bot Admin role.
- If the specified queue category does not have a `#queue` channel.

### Example Usage

```bash
/clear ECS32A
```

## `/cleanup <queue_name>`

Debug feature. If the embeds in a queue were accidentally deleted, this command will ask the queue to perform a clean render.

### Access Level

Bot Admin.

### Throws

`CommandParseError`

- If the user does not have the Bot Admin role.
- If the specified queue category does not have a `#queue` channel.

### Example Usage

```bash
/cleanup ECS32A
```

## `/cleanup_help_ch`

Debug feature. If the embeds in a the help channels were accidentally deleted, this command will re-send all the help channel embeds.

### Access Level

Bot Admin.

### Throws

`CommandParseError`

- If the user does not have the Bot Admin role.

### Example Usage

```bash
/cleanup_help_ch
```

## `/queue <add | remove> <queue_name>`

This command has 2 sub-commands.

`/queue add <queue_name>`

- Creates a new category with the name entered in ``queue_name`` and creates the #queue and #chat text channels within it.

`/queue remove <queue_name>`

- Deletes an existing category with the name entered in ``queue_name`` and the channels within it.

### Access Level

Bot Admin.

### Throws

`CommandParseError`

- If the user does not have the Bot Admin role.
- If a queue with the same name already exists when using `/queue add`
- If `/queue remove` was invoked in the queue category that the user wants to delete. YABOB will prompt the user to use the command in another text channel.

### Example Usage

```bash
/queue add ECS32A
/queue remove ECS32B
```

# Button List

## `[Join]`

Placed below the queue embed. Enqueues the user on button click.

### Access Level

Anyone with a verified email.

### Throws

`CommandParseError`

- If the `#queue` channel does not have a parent category.

- If the user does not have a verified email.

## `[Leave]`

Placed below the queue embed. Removes the user from the queue on button click.

### Access Level

Anyone with a verified email.

### Throws

`CommandParseError`

- If the `#queue` channel does not have a parent category.
- If the user does not have a verified email.

## `[Notify When Open]`

Adds the user to the notification group for that queue on button click. The user will be automatically removed from the notification group once the queue is open.

### Access Level

Anyone with a verified email.

### Throws

`CommandParseError`

- If the `#queue` channel does not have a parent category.
- If the user does not have a verified email.

`QueueError`

- If the user is already in the notification group.

## `[Remove Notifications]`

Adds the user to the notification group for that queue on button click. The user will be automatically removed from the notification group once the queue is open.

### Access Level

Anyone with a verified email.

### Throws

`CommandParseError`

- If the `#queue` channel does not have a parent category.
- If the user does not have a verified email.

`QueueError`

- If the user is not in the notification group.
