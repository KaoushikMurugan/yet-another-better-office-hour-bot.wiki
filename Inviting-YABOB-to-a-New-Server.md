**This setup guide applies to YABOB v4.3 and above.**

1.  Create a discord server
2.  Use the [invite link](https://discord.com/oauth2/authorize?client_id=967586305959657482&permissions=8&scope=bot) to invite YABOB to your server
3.  YABOB will send you a direct message asking you to give it the highest role. The message will look like:

    <div align='center'>
    <img width="533" alt="Screenshot 2023-01-03 at 8 10 25 PM" src="https://user-images.githubusercontent.com/60045212/210482997-d6e911a5-e62b-457a-b27f-53704e19a4d1.png">
    </div>

    Go to Server Settings $\to$ Roles and drag the `YABOB` role all the way to the top. Save the setting.

    <div align='center'>
    <img width="531" alt="Screenshot 2023-01-03 at 8 12 29 PM" src="https://user-images.githubusercontent.com/60045212/210483340-8c5cc272-8406-477b-abec-c97db396b353.png">    
    </div>

    Now YABOB will send you another direct message saying that it has gotten the highest role and is initializing for your server.

4.  After about 5 seconds, YABOB will ask you to set up the hierarchy roles for your server. If you don't have any roles in the server, use either the `[Create New Roles]` or `[Create New Roles (@everyone is student)]` option. You can see the full documentation [here](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Configure-YABOB-Settings-For-Your-Server#server-roles).

    <div align='center'>
    <img width="525" alt="Screenshot 2023-01-03 at 8 21 56 PM" src="https://user-images.githubusercontent.com/60045212/210484286-8d35e5a3-c180-4b46-b7ac-c85fc9efd4e1.png">
    </div>

5.  Now you are ready to create queues! In your server, use `/queue add` to create some new queues.

6.  (Optional) You can batch create office hour voice channels easily with `/create_offices`. YABOB will configure the voice channel permissions for you based on the roles you selected in step 6.

7.  (Optional) You can further configure YABOB settings with the `/settings` command. Learn more about YABOB settings [here](https://github.com/KaoushikMurugan/yet-another-better-office-hour-bot/wiki/Configure-YABOB-Settings-For-Your-Server).
