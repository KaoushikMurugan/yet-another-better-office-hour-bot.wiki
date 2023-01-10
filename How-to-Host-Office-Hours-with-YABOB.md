<div align='center'>
<img src = 'https://user-images.githubusercontent.com/60045212/211683108-834e58a3-85fa-4e7a-8b3f-f1dd57a73e97.svg' />
</div>

Updated Jan.10, 2023

This page assumes that you have already invited YABOB to your server and created at least 1 queue. If not, please refer to the [Invite Procedure Page](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Inviting-YABOB-to-a-New-Server) to get started.

# Access Level Roles

YABOB interacts with 3 roles on your server.

-   Bot Admin: Members with total control over YABOB.

-   Staff: Members that can host office hours and open queues.

-   Student: Members that can join queues and get help.

These roles are treated as access level roles and restricts members of your server from accessing certain commands. For example, [`/clear_all`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#clear_all) could be a disastrous command if everyone has access to it.

To get started, we recommend:

-   Giving the Bot Admin role to the administration team of the server. This could be the professor(s) of a course, the manager of a tutoring service etc.

-   Giving the Staff role to the teaching assistants / tutors / staff members.

-   Giving the Student role to everyone else or members that have verified their identity. (Example: Some servers require students to have a valid school email.)

# Office Hour Protocol

Before starting office hours, staff members need to be given queue roles of the queues they are approved to help for. These roles are automatically created when you use `/queue add <queue_name>` and have the same name as the queue category. For example, if your queue is called "Class A", then the queue role is also called "Class A".

A typical office hour session goes like this:

1. `Staff` opens queues with `/start` and joins a voice channel.

2. `Student` joins the queues they need help with by pressing the `[Join]` button or using the `/enqueue` command.

    `Staff` will receive a direct message from YABOB saying that a student has joined a queue.

3. `Staff` uses `/next` to dequeue a student

    `Student` who was dequeued receives a direct message from YABOB saying that it's their turn to join the office hour voice channel. This message also contains a link to that voice channel.

4. `Student` joins the voice channel and get help.

5. `Student` leaves the VC after they are done receiving help.

6. `Staff` uses `/stop` to close the queues.

# Advanced Usage

In addition to the protocol above, there are also more in-depth commands you can use to fully control your office hours:

1. You can use [`/pause`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#pause) and [`/resume`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#resume) to temporarily stop accepting new students.

2. You can ask students to submit a short description of what they need help with when they join the queue. This can be done with [`/prompt_help_topic on`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#prompt_help_topic) or inside the [settings menu](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Configure-YABOB-Settings-For-Your-Server).

3. You can track staff member's attendance and conduct analytics with the [Google Sheets Logging Extension](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Extension-Commands#-google-sheet-logging).

4. You can require students to be verified through some method before they are allowed to join queues. For example, you can invite another email verification bot that automatically gives new members the `@Student` access level role when they verify their email.

5. Send a message to students after they leave the voice channel with [`/set_after_session_msg`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#set_after_session_msg) or through the settings menu.


There are many more commands and settings you can use beyond what we have described here in the [Built-in Commands](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#set_after_session_msg) and [Extension Commands](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Extension-Commands) page. Happy hosting office hours!