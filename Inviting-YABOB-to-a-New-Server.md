<div align='center'>
<img src="https://user-images.githubusercontent.com/60045212/211231420-f7d9f46a-507a-4e60-a554-4d99ac4e0dc7.svg"/>
</div>

> [!CAUTION] 
> Feb. 2024 **All of the docs have been moved to https://tomli380576.github.io/yabob-docs/.** 
> We will slowly remove the docs in the wiki tab as they will no longer be maintained.

**This setup guide applies to YABOB v4.3 and above.**

<a href='https://discord.com/api/oauth2/authorize?client_id=967586305959657482&permissions=8&scope=bot' target="_blank"><img alt='' src='https://img.shields.io/badge/Deployed Version Invite Link-100000?style=for-the-badge&logo=&logoColor=white&labelColor=ff6188&color=ff6188'/></a>

## Video Guide

<a href='https://www.youtube.com/watch?v=e7CpJED-c7w' target="_blank"><img alt='YouTube' src='https://img.shields.io/badge/Video Guide-100000?style=for-the-badge&logo=YouTube&logoColor=white&labelColor=ff0000&color=ff0000'/></a>


## Text Guide
1.  Create a discord server
2.  Use the [invite link](https://discord.com/oauth2/authorize?client_id=967586305959657482&permissions=8&scope=bot) to invite YABOB to your server
3.  If other roles exist on your server, YABOB will send you a direct message asking you to give it the highest role. The message will look like:

    <div align='center'>
    <img width="533" alt="Screenshot 2023-01-03 at 8 10 25 PM" src="https://user-images.githubusercontent.com/60045212/211128697-ccf287c9-8f75-48fc-a856-ca5cb498e87a.png">
    </div>

    Go to Server Settings $\to$ Roles and drag the `YABOB` role all the way to the top. Save the setting.

    Now YABOB will send you another direct message saying that it has gotten the highest role and is initializing for your server.

    <div align='center'>
    <img width="531" alt="Screenshot 2023-01-03 at 8 12 29 PM" src="https://user-images.githubusercontent.com/60045212/211128723-c208ccf5-76f3-4620-ab22-b44d1cae996d.png">    
    </div>

4.  YABOB will now ask you to set up the access level roles for your server. If you don't have any roles in the server, you can use either the `[Create New Roles]` or `[Create New Roles (@everyone is student)]` option for quick setup. You can see the full documentation [here](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Configure-YABOB-Settings-For-Your-Server#server-roles).

    <div align='center'>
    <img width="525" alt="Screenshot 2023-01-03 at 8 21 56 PM" src="https://user-images.githubusercontent.com/60045212/211129036-5946fe37-5cf6-41f2-a4e7-a0ef845dd6ea.png">
    </div>

    After you make a choice, YABOB will save your settings and update the message:

    <div align='center'>
    <img width="525" alt="Screenshot 2023-01-03 at 8 21 56 PM" src="https://user-images.githubusercontent.com/60045212/211128775-4faa109b-fddd-4a30-a688-2c9bd09a43bb.png">
    </div>

5.  Now you are ready to create queues! In your server, use [`/queue add`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#queue-add--remove-queue_name) to create some new queues.

6.  (Optional) You can batch create office hour voice channels easily with [`/create_offices`](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Built-in-Commands#create_offices-category_name-office_name-number_of_offices). YABOB will configure the voice channel permissions for you based on the roles you selected in step 4.

7.  (Optional) You can further configure YABOB settings with the `/settings` command. Learn more about YABOB settings [here](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Configure-YABOB-Settings-For-Your-Server).

8.  (Optional) When you are no longer using a server for your office hours, simply delete the server itself or kick YABOB from that server.
