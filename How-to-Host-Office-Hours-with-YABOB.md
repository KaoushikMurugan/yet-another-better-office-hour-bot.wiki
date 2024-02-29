<div align='center'>
<img src = 'https://user-images.githubusercontent.com/60045212/211683108-834e58a3-85fa-4e7a-8b3f-f1dd57a73e97.svg' />
</div>

> [!CAUTION] 
> Feb. 2024 **All of the docs have been moved to https://tomli380576.github.io/yabob-docs/.** 
> We will slowly remove the docs in the wiki tab as they will no longer be maintained.

Updated Jan.10, 2023

This page assumes that you have already invited YABOB to your server and created at least 1 queue. If not, please refer to the [Invite Procedure Page](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Inviting-YABOB-to-a-New-Server) to get started.

# Access Level Roles

If you are not familiar with Discord roles, check out this [official explanation](https://support.discord.com/hc/en-us/articles/214836687-Role-Management-101).

YABOB interacts with 3 roles on your server.

-   **Bot Admin**: Members with total control over YABOB.

    The default bot admin role created during server initialization is: <img width="70" height='20' alt="Screenshot 2023-01-13 at 4 00 01 PM" src="https://user-images.githubusercontent.com/60045212/212439297-741d077c-7067-49a4-ae4c-c931e3ab569f.png">

-   **Staff**: Members that can host office hours and open queues.

    The default staff role created during server initialization is: <img width="45" height='20' alt="Screenshot 2023-01-13 at 4 00 39 PM" src="https://user-images.githubusercontent.com/60045212/212439348-3dc782be-8158-44ec-b0f3-98bdb160b027.png">

-   **Student**: Members that can join queues and get help.

    The default student role created during server initialization is: <img width="55" height='20' alt="Screenshot 2023-01-13 at 4 01 19 PM" src="https://user-images.githubusercontent.com/60045212/212439398-559f132e-9128-4e07-a1bf-b993b7232dba.png">

These roles are treated as access level roles and used to restrict members of your server from accessing certain commands. For example, [`/clear_all`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#clear_all) could be a disastrous command if everyone has access to it.

To get started, we recommend:

-   Giving the Bot Admin role to the administration team of the server. This could be the professor(s) of a course, the managers of a tutoring service etc.

-   Giving the Staff role to the teaching assistants / tutors / staff members.

-   Giving the Student role to everyone else or members that have verified their identity. (Example: Some servers require students to have a valid school email.)

# Office Hour Protocol

Before starting office hours, staff members need to be given queue roles of the queues they are approved to help for. These roles are automatically created when you use `/queue add <queue_name>` and have the same name as the queue category. For example, if your queue is called "Class A", then the queue role is also called "Class A".

A typical office hour session goes like this:

1. `Staff` opens queues with [`/start`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#start) and joins a voice channel.

2. `Student` joins the queues they need help with by pressing the [`[Join]`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#start) button or using the [`/enqueue`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#enqueue) command.

    `Staff` will receive a direct message from YABOB saying that a student has joined a queue.

3. `Staff` uses [`/next`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#next) to dequeue a student.

    `Student` who was dequeued receives a direct message from YABOB saying that it's their turn to join the office hour voice channel. This message also contains a link to that voice channel.

4. `Student` joins the voice channel and get help.

5. `Student` leaves the voice channel after they are done receiving help.

6. `Staff` uses [`/stop`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#next) to close the queues.

If you are not familiar with discord voice channel features, [check out this official guide](https://support.discord.com/hc/en-us/articles/360045138571-Beginner-s-Guide-to-Discord#h_93cf0203-d5bb-4e02-b1b2-80dad445895d).

# Advanced Usage (Staff & Bot Admin)

In addition to the protocol above, there are also more in-depth commands you can use to fully control your office hours:

1. You can use [`/pause`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#pause) and [`/resume`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#resume) to temporarily stop accepting new students.

2. You can ask students to submit a short description of what they need help with when they join the queue. This can be done with [`/prompt_help_topic on`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#prompt_help_topic) or inside the [settings menu](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Configure-YABOB-Settings-For-Your-Server).

3. You can track staff member's attendance and conduct analytics with the [Google Sheets Logging Extension](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Extension-Commands#-google-sheet-logging).

4. You can require students to be verified through some method before they are allowed to join queues. For example, you can invite another email verification bot that automatically gives new members the `@Student` access level role when they verify their email.

5. Send a message to students after they leave the voice channel with [`/set_after_session_msg`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#set_after_session_msg) or through the settings menu.

# Advanced Usage (Students)

1. Although the voice channels are hidden from you, the voice channel status is still visible inside #queue channels. If a staff member is busy helping students, you will see that they are "Busy in \<Voice Channel Name>"

2. You can see when there will be more office hour sessions directly inside #queue channels with the "Upcoming Sessions" embed from the Google Calendar Extension.

3. (If @Bot Admins completed the setup) You can use [`/when_next`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Extension-Commands#when_next) to ask YABOB to fetch from the linked google calendar and list upcoming office hour sessions.

4. Look for the cat in queues! It's very mysterious and only has <10% chance of showing up.

5. See what YABOB is doing by checking its [discord presence](https://discord.com/rich-presence#:~:text=Players%20love%20to%20show%20off,A%20fit%20for%20all%20genres)!

There are many more commands and settings you can use beyond what we have described here in the [Built-in Commands](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#set_after_session_msg) and [Extension Commands](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Extension-Commands) page. Happy hosting office hours!
