<div align="center">

<h1 style="font-size: 5em">
<img src="https://i.postimg.cc/dVkg4XFf/BOB-pfp.png" width = "50px">&nbsp;
$\Huge{\textsf{YABOB  V4.0 | Server Logs}}$
</h1>

</div>


# Reading the logs
By default, the 2 built in command handlers will log in the follwing format.

## Commands

```
[9/2/2022, 7:42:49 PM] User gigachad2 used /enqueue queue_name:101434927459000003919
```

It will have a time stamp in cyan (could be a different color depending on what your terminal think cyan means), then the user's `displayName` and what command they used. The huge number is the channel ID of the `queue_name` argument.


## Buttons

Similar format, except that the word wrapped in brackets is the `customId` of the button.

```
[9/2/2022, 7:33:59 PM] User gigachad1 used [notif] in queue: class a.
```
