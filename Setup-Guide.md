<div align="center">
<img width="800" alt="Screen Shot 2022-09-03 at 5 46 50 PM" src="https://user-images.githubusercontent.com/60045212/188292444-a2c0f7d8-92af-4cca-9181-772ced0e77c8.png">
</h1>

</div>

Written on Sep. 2, 2022

# System Requirements

Install [Node.js V18](https://nodejs.org/en/)

# Step 1. Discord Developer Account, BOB App ID

1. Make a discord server.

2. Follow [Discord's Official Document](https://discordpy.readthedocs.io/en/latest/discord.html) and create a bot account.

    a. For the bot permissions at step 6 in the above documentation, choose <span style='color: orange'>**Administrator**</span>.

3. Look for `APPLICATION ID` in the **General Information** tab. This is your <span style='color: #ff9186'>**YABOB_APP_ID**</span>.

4. Look for `TOKEN` in the **Bot** tab (it has a reset token button next to it). This is your <span style='color: #ff9186'>**YABOB_BOT_TOKEN**</span>.

5. In the **Bot** tab, enable all the **Privileged Gateway Intents**.

6. In the OAuth2 $\to$ URL Generator tab, select **`bot`** in scopes, then select **`Administrator`** in bot permissions. Finally copy the generated URL at the bottom and paste it in your browser.

7. Opening the link will prompt you to invite your YABOB instance! Simply choose the server that you want to invite YABOB to.

8. If you are inviting YABOB to a **server with existing roles**, YABOB will prompt you to give it the highest role. Once you have saved the role settings, YABOB will DM you again saying that it got the highest role. **Make sure that YABOB's role name is the same as YABOB's username.**

# Step 2. Running YABOB without extensions

1. Clone the source code

    ``` bash
    git clone https://github.com/KaoushikMurugan/YABOB && cd YABOB
    ```

2. Then make a ``.env`` file in the **current directory** with the following format: (All the right hand sides are strings)

    ``` plaintext
    YABOB_APP_ID = [Insert Discord Application ID here]
    YABOB_BOT_TOKEN = [Insert Discord BOT Token here]
    ```

    For example:

     ``` plaintext
    YABOB_APP_ID = "1234567890"
    YABOB_BOT_TOKEN = "qwertyuoikhjgSDJAHGiqdhqweKDSHahjsgdzxvcbzxvcmbn"
    ```

3. Install all the dependencies:

    ``` bash
    npm install
    ```

4. Now you can run the bot with the fundamental functionalities using this command: (**Don't forget the space between the 2 dashes and `noExtensions`**)

    ```bash
    npm run prod -- noExtensions=true
    ```

5. For development run this (prod suppresses all warnings):

    ```bash
    npm run dev -- noExtensions=true
    ```

# Step 3. Setting up extensions (optional)

Right now you have a functioning YABOB! To make YABOB more useful and customizable, we developed the extensions feature in Version 4.

YABOB comes with 3 built in extensions:

1. **Attendance Extension**: Utilizes Google Sheets to track tutor/helper attendance and make sure they are following their schedules.

2. **Firebase Backup Extension**: Utilizes [Google Firebase Database](https://firebase.google.com/) to backup server data. In case the bot crashes, the most recent snapshot will be stored in firebase and ready to be restored on next startup.

3. **Google Calendar Extension (Queue Level & Command Level)**: Utilizes Google Calendar to display upcoming help sessions in the queue.

## Ignoring Credentials

For development, run this command in the `YABOB` directory:

``` bash
git update-index --skip-worktree ./src/extensions/extension-credentials/*
```

This will ignore all changes in the credentials directory.

If the file structure changes in the future and requires new commits, run this:

``` bash
git update-index --no-skip-worktree ./src/extensions/extension-credentials/*
```

and Git will track these files again. Then ignore the changes after updates.

## Attendance Extension Requirements

### Service Account Key

1. Go to [Google Cloud](console.cloud.google.com) and add your google account of choice.

2. Click Select a Project on the top left and create a new project.

3. Then go to API & Services $\to$ *Credentials* tab $\to$ Create Credentials $\to$ Service Account.

4. Follow the guide to create a service account. Enable Owner Permission.

5. Once you are back at the *Credentials* tab, click on the account you just created $\to$ KEYS $\to$ Add Key: Create New Key $\to$ Choose JSON $\to$ It will prompt you to download your key.

    <img width="800" alt="Screen Shot 2022-09-01 at 12 10 18 AM" src="https://user-images.githubusercontent.com/60045212/188524386-11b98544-2af1-4d7a-9001-8a34b13363d5.png">

6. Copy the corresponding values of this JSON file into `YABOB/src/extensions/extension-credentials/gcs_service_account_key.json`.

   - `client_email` into `client_email`
   - `private_key` into `private_key`

### Google Sheets API

1. Still in the Google Cloud Console, go to APIs and Services $\to$ Enabled APIs & Services.

    <img width="800" alt="Screen Shot 2022-09-01 at 12 17 55 AM" src="https://user-images.githubusercontent.com/60045212/188524292-21dda450-af18-4ed7-9e61-14cd309b8dad.png">

2. Click on ENABLE APIS AND SERVICES.

3. Search for Google Sheets, Click on that then click ENABLE.

Now we have access to google sheets, we just need the sheet itself.

### Google Sheets ID

1. Create an empty Google Sheet and share the sheet to YABOB's service account email.

    - You can find the email in this field inside `gcs_service_account_key.json`.

        <img width="135" alt="Screen Shot 2022-09-05 at 8 36 12 PM" src="https://user-images.githubusercontent.com/60045212/188541795-71c8e009-2abe-43d7-b2b5-392dba8276f9.png">

2. The google sheets URL looks like this:

   ```plaintext
   https://docs.google.com/spreadsheets/d/<very long string here>/edit
   ```

   That very long string is your  <span style='color: #ff9186'>**YABOB_GOOGLE_SHEET_ID**</span>.

3. Go to `YABOB/src/extensions/extension-credentials/attendance-config.json`

4. Fill in `YABOB_GOOGLE_SHEET_ID` with the string you just found.

## Calendar Extension Requirements

### Google Calendar API

**Before you start (For non UCD CS Tutoring setup)**:

- The built in extension only parses calendar titles for UCD CS Tutoring. Custom parsing function is required to work outside UCD CS Tutoring. You can disable this particular extension by going to `YABOB/src/help-queue/help-queue.ts` and find this line:

    ```ts
    const queueExtensions = disableExtensions
            ? []
            : await Promise.all([
                CalendarExtension.load(
                    1, // renderIndex
                    queueChannel.queueName
                )
            ]);
    ```

    change it to:

    ```ts
    const queueExtensions = [];
    ```

1. Create a google calendar.

2. Go to that particular calendar's `Settings and Sharing` tab. Tick the **Make available to public** checkbox.

3. Scrolling down will take you do the **Integrate Calendar** Section. Copy the **Calendar ID**. It should end with `calendar.google.com`. This is your <span style='color: #ff9186'>**YABOB_GOOGLE_CALENDAR_ID**</span>

4. Go to [Google Cloud](console.cloud.google.com), then go to APIs and Services $\to$ Enabled APIs & Services

5. Enable the Calendar API

6. Still in APIs and Services, go to ***Credentials*** $\to$ CREATE CREDENTIALS: **API KEY**

7. Now you will be prompted with a long string. You can limit the scopes of this key by following the guide on screen. This is your <span style='color: #ff9186'>**YABOB_GOOGLE_API_KEY**</span>

8. Go to `YABOB/src/extensions/extension-credentials/calendar-config.json`, fill in `YABOB_GOOGLE_CALENDAR_ID` and `YABOB_GOOGLE_API_KEY`.

9. Continue to setup the firebase extension (credentials required for calendar backup) 

## Firebase Extension Requirements

1. Go to [Google Firebase Console](https://firebase.google.com/) and sign in with a google account.

2. Click **CREATE A PROJECT** and follow the guide.
   1. If you made a google cloud project from setting up one of the above extensions, you can choose that one.

3. One the left $\to$ All products $\to$ Cloud Firestore, create a new database. Wait for it to finish.

4. One the left, Settings $\to$ Project Settings $\to$ Service Accounts $\to$ Generate New Private Key. This will prompt you to download a JSON file.

5. Go to `YABOB/src/extensions/extension-credentials/fbs_service_account_key.json`

6. From the file you just downloaded:

    - Put the value of `project_id` into `projectId`
    - Put the value of `private_key` into `privateKey`
    - Put the value of `client_email` into `clientEmail`

    <div align = 'center'>
    <img width="138" alt="Screen Shot 2022-09-05 at 3 10 25 PM" src="https://user-images.githubusercontent.com/60045212/188516376-853cd435-29ed-440f-8404-23c1f38f27b4.png">
    </div>

# Final Check

Everything field in each of the JSON file in the `extension-credentials` folder should now have a value.

# Step 4. Running with Extensions

Remove the `-- noExtension` flag from step 2.

```bash
npm run prod
```

Or:

```bash
npm run dev
```
