<div align='center'>
<img width="886" alt="Screen Shot 2022-09-07 at 3 24 38 PM" src="https://user-images.githubusercontent.com/60045212/188994220-10cb406f-f73b-4a19-af97-43b34a7c40bc.png">
</div>

# Calendar Extension Commands

## `/set_calendar <calendar_id>`
Changes the calendar that the queue level extension reads from.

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

Generates a calendar summary string that is guaranteed to be parsable by the extension's parser.

### Access Level

Bot Admin and Staff.

### Throws

Nothing.

### Example Usage

```plaintext
/make_calendar_string John class1 class2 ...
```

will return `John - class1, class2`

# Calendar Extension Buttons

## [Refresh Upcoming Hours]

Allows the user to manually refresh the calendar embed for 1 queue.

### Access Level

Anyone.

### Throws

Nothing.



