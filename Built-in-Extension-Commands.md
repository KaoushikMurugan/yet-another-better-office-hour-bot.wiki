<div align='center'>
<img  alt="yet another better office hours bot" src="https://user-images.githubusercontent.com/60045212/201445211-c8c3d1da-1cbf-4942-8504-301e2a5a5f8f.svg">
</div>

# Calendar Extension Commands

## `/set_calendar <calendar_id>`
Changes the calendar that the queue level extension reads from. This will trigger an embed update in all the queues.

### Access Level

Bot Admin.

### Throws

`CalendarConnectionError`

- If google calendar api thinks this new id is not valid.

### Example Usage

```plaintext
/set_calendar asdfghjklqwertyuiop@google.calendar
```

## `/when_next`

Fetches from the calendar and displays upcoming office hour sessions.

### Access Level

Anyone.

### Throws 

Nothing.

### Example Usage

```plaintext
/when_next
```

## `/make_calendar_string <displayName> <queue_1> <queue_2> ...`

Generates a calendar summary string that is guaranteed to be parsable by the extension's parser. This will trigger an embed update in all the queues.

### Access Level

Bot Admin and Staff.

### Throws

`CommandParseError` if any of the given queues is not a valid queue category

### Example Usage

```plaintext
/make_calendar_string John class1 class2 ...
```

will return `John - class1, class2`

## `/make_calendar_string_all`

Generates a parsable calendar summary string for ALL the queues this user is approved for. This will trigger an embed update in all the queues.

### Access Level

Bot Admin and Staff.

### Throws

Nothing. (TODO: add an error if the user doesn't have any queue roles)

### Example Usage

```plaintext
/make_calendar_string_all John
```

will return `John - class1, class2` if John has the roles class 1 and class 2


# Calendar Extension Buttons

## [Refresh Upcoming Hours]

Allows the user to manually refresh the calendar embed for 1 queue.

### Access Level

Anyone.

### Throws

Nothing.

# Google Sheet Logging Extension Commands


