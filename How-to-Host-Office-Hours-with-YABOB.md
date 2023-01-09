This page assumes that you have already invited YABOB to your server and created at least 1 queue. If not, please refer to the [Invite Procedure Page](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Inviting-YABOB-to-a-New-Server) to get started.

# Access Level Roles

YABOB interacts with 3 roles on your server.

-   Bot Admin: Members with total control over YABOB.

-   Staff: Members that can host office hours and open queues.

-   Student: Members that can join queues and get help.

These roles are treated as access level roles and restricts members of your server from accessing certain commands.

To get started, we recommend:

-   Giving the Bot Admin role to the administration team of the server.

-   Giving the Staff role to the teaching assistants / tutors / staff members.

-   Giving the Student role to everyone else or members that have verified their identity. (Example: Some servers require students to have a valid school email.)

# Office Hour Protocol

Before starting office hours, staff members need to be given queue roles of the queues they are approved to help for. These roles are automatically created when you use `/queue add <queue_name>`.

A typical office hour session goes like this:

1. `Staff` opens queues with `/start` and joins a voice channel.

2. `Student` joins the queues they need help with by pressing the `[Join]` button or using the `/enqueue` command.

    `Staff` will receive a direct message from YABOB saying that a student has joined a queue.

3. `Staff` uses `/next` to dequeue a student

    `Student` who was dequeued receives a direct message from YABOB saying that it's their turn to join the office hour voice channel. This message also contains a link to that voice channel.

4. `Student` joins the voice channel and get help.

5. `Student` leaves the VC after they are done receiving help.

6. `Staff` uses `/stop` to close the queues.





