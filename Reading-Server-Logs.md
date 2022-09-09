<div align="center">
<img width="800" alt="Screen Shot 2022-09-03 at 5 47 39 PM" src="https://user-images.githubusercontent.com/60045212/188292462-4b6df430-66a6-4e93-9a7b-f423b6970349.png">
</div>

# Reading the logs
By default, the 2 built in command handlers will log to the console with the following format.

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
