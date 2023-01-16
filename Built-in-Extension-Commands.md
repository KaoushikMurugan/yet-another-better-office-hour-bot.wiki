<div align='center'>
<img  alt="yet another better office hours bot" src="https://user-images.githubusercontent.com/60045212/201445211-c8c3d1da-1cbf-4942-8504-301e2a5a5f8f.svg">
</div>

Updated Jan.9, 2023

# What are YABOB Extensions?

Since the beginning of YABOB v4.0, we switched over to a new implementation that separates base YABOB and YABOB extensions. This has enabled YABOB to have significantly better performance and allows us to develop new features more quickly.

YABOB extension commands do NOT affect base YABOB's behavior but rather listens for events happening in base YABOB and then shows different information in the #queue channel or in external resources.

## Format

The format in all of the following sections will be the same as the [Built in Commands](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands) page with a new subtitle:

**Side Effects**: What will happen outside of discord.

# 📅 Session Calendar Extension

This extension reads from a google calendar you provide and manages the `Upcoming Sessions` embed inside queue channels to display upcoming office hours sessions. All of the following commands will affect what's being displayed in that embed.

# Calendar Extension Commands

## `/set_calendar <calendar_id>`

Changes the calendar this server reads from for office hour events.

### How to find this calendar id

1. Open Google Calendar, click the 3 dots on the calendar that you want to use $\to$ click `Settings and Sharing`.

2. Click `Make available to public`

 <div align='center'>
 <img width="450" alt="Screenshot 2023-01-09 at 10 01 08 PM" src="https://user-images.githubusercontent.com/60045212/211473315-7196c6f0-4cbd-40bc-92d5-f69e82f8476d.png">
 </div>

3. Scroll down to `Integrate Calendar` and copy the string under `Calendar ID`. This is the id string of your calendar

 <div align='center'>
 <img width="450" alt="Screenshot 2023-01-09 at 10 02 56 PM" src="https://user-images.githubusercontent.com/60045212/211473831-ca1c94a4-87b6-4f80-88f8-d6aa790eff40.png">
 </div>

### Access Level

Bot Admin.

### Throws

`CommandParseError`

-   If the user does not have the Bot Admin Role

`CalendarConnectionError`

-   If google calendar api thinks this new id is not valid. This will happen if the calendar is not public.

### Example Usage

```plaintext
/set_calendar asdfghjklqwertyuiop@group.google.calendar.com
```

### Side Effect

If the calendar id is valid, an embed update in all the queues will be triggered. This id will also be backed up.

## `/when_next`

Fetches from the calendar and displays upcoming office hour sessions.

### Access Level

Student.

### Throws

Nothing.

### Example Usage

```plaintext
/when_next
```

## `/make_calendar_string <displayName> <queue_1> <queue_2> ...`

Generates a calendar summary string that is guaranteed to be recognized by this extension. This string needs to be put inside the calendar event's **description** section for the `Upcoming Session` embed to recognize it.

### Access Level

Bot Admin and Staff.

### Throws

`CommandParseError`

-   If the user does not have the Staff role or the Bot Admin role
-   If any of the given queues is not a valid queue category

### Example Usage

```plaintext
/make_calendar_string John class1 class2 ...
```

will return `YABOB_START John - class1, class2 YABOB_END`

After putting this string inside the calendar events, you can press `Refresh Upcoming Sessions` to refresh the embed. Your name and the calendar title should now show up.

### Side Effect

A backup is triggered.

## `/make_calendar_string_all`

Generates a parsable calendar summary string for ALL the queues this user is approved for. This will trigger an embed update in all the queues.

### Access Level

Bot Admin and Staff.

### Throws

Nothing.

### Example Usage

```plaintext
/make_calendar_string_all John
```

will return `John - class1, class2` if John has the roles class 1 and class 2

# Calendar Extension Buttons

## [Refresh Upcoming Hours]

<img width="228" alt="Screenshot 2023-01-09 at 10 10 15 PM" src="https://user-images.githubusercontent.com/60045212/211474708-db5c4143-7229-479d-895a-a4e6232abfda.png">

Allows the user to manually refresh the calendar embed for 1 queue.

### Access Level

Anyone.

### Throws

Nothing.

# 📊 Google Sheet Logging

This extension logs attendance hours and help session history to a google sheet you provide. For each server, this extension will create 2 google sheet worksheets:

`<Your Server Name> Attendance Logs`

Tracks attendance of each staff member with the following information

-   **Helper Username** - The discord user name of the helper
-   **Discord ID** - The discord id of the helper
-   **Time In** - When the helper started helping by using `/start`
-   **Time Out** - When the helper stopped helping by using `/stop`
-   **Helped Students** - The names of the students that received help
-   **Session Time (ms)** - How much time elapsed between `/start` and `/stop` in milliseconds.
-   **Active Time (ms)** - How much time was the helper actually helping students in a voice channel. This is tracked by recording the time a student stayed in a voice channel.
-   **Number of Students Helped** The total number of students helped, synced with **Helped Students**.

`<Your Server Name> Help Session Logs`

Tracks how many students were being helped on your server.

-   Student Username
-   Student Discord ID
-   Helper Username
-   Helper Discord ID
-   **Session Start** - When did the student join the voice channel.
-   **Session End** - When did the student leave the voice channel
-   **Wait Start** - When did the student started waiting.
-   **Queue Name** - Which queue did the student get help from.
-   **Wait Time (ms)** - How long did the student wait before getting dequeued.
-   **Session Time (ms)** - How long were the student in the voice channel getting help.

# Google Sheet Logging Commands

## `/set_google_sheet`

Changes which google sheet to log to. As of v4.3, no data migration happens when you change to a new google sheet.

### How to find this google sheet id

A google sheet's URL looks like this:

```
https://docs.google.com/spreadsheets/d/<thisVeryLongStringIsYourGoogleSheetIdYesItsReallyLong>/edit
```

The string after `d/` and before `/edit` is your google sheet id.

### Access Level

Bot Admin

### Throws

`CommandParseError`

-   If the user doesn't have the Bot Admin role.

`GoogleSheetConnectionError`

-   If this google sheet is not accessible. This can happen if you did not share the google sheet with the YABOB inside your server. Don't worry, YABOB will tell you what its email address is when this error happens.

### Side Effect

No visible side effect. The next log will be written to this new google sheet.

## `/stats`

This command has 2 subcommands:

`/stats helper`

Returns an embed showing the statistic of a helper. The stats include:

-   Help sessions
-   Total available time
-   Total helping time
-   Number of student sessions
-   Unique students helped
-   Returning students
-   Average session time
-   Average wait time

`/stats server`

Returns an embed showing the statistic of the entire server. The stats are the same as `/stats helper`.

### Options

`time_frame` Required Parameter. Specifies which time period should the stats come from: All Time, Past Month, or Past Week.

### Access Level

Everyone.

### Throws

`Error` (This will be updated with a different error)

-   If there's no `Help Session Logs` worksheet of your server.
