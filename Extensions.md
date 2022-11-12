<div align ='center'>
<img src = "https://user-images.githubusercontent.com/60045212/201445177-f9374552-cf4a-4ded-a1d1-6f92483fcd2c.svg"/>
</div>


**IMPORTANT UPDATE** The entire extension interface is being refactored to support more complicated extensions. The following information is still relevant as of Nov.11, but will be changed soon.

Updated on Sep. 12, 2022

# So you want to build your own extensions...

That's great! YABOB V4 is designed to be customizable and extensible. So we provided the following 3 levels of extensions interfaces.

1. Server Level
2. Queue Level
3. Interaction Level

Server and Queue extensions will be able to get data from the base YABOB using the [Observer Pattern](https://refactoring.guru/design-patterns/observer). Interaction level extension can add custom commands/buttons allowing users to interact with your extensions.

The 3 levels **never directly interact with each other** by design. But an extension that support multiple levels is possible. [**See Details**](#accessing-external-data-in-extensions)

Everything in the following interfaces are optional. Make sure your extension inherit from the concrete base classes described below.

## Parameters

Even though all parameters are marked as `ReadOnly`, it's still possible to call the public methods. DO NOT do this as this may alter the internal states of `AttendingServerV2` or `HelpQueueV2`. Getters and data members are safe to access.


# Server Level Extensions

These extensions are loaded when an instance of `AttendingServerV2` is created.

```ts
interface IServerExtension {
    onServerInitSuccess: (server: Readonly<AttendingServerV2>) => Promise<void>;
    onAllQueuesInit: (
        server: Readonly<AttendingServerV2>,
        allQueues: ReadonlyArray<HelpQueueV2>
    ) => Promise<void>;
    onQueueDelete: (
        server: Readonly<AttendingServerV2>,
        deletedQueue: Readonly<HelpQueueV2>
    ) => Promise<void>;
    onDequeueFirst: (
        server: Readonly<AttendingServerV2>,
        dequeuedStudent: Readonly<Helpee>
    ) => Promise<void>;
    onHelperStartHelping: (
        server: Readonly<AttendingServerV2>,
        helper: Readonly<Omit<Helper, 'helpEnd'>>
    ) => Promise<void>;
    onHelperStopHelping: (
        server: Readonly<AttendingServerV2>,
        helper: Readonly<Required<Helper>>
    ) => Promise<void>;
    onServerPeriodicUpdate: (
        server: Readonly<AttendingServerV2>,
        isFirstCall: boolean
    ) => Promise<void>;
    onStudentJoinVC: (
        server: Readonly<AttendingServerV2>,
        studentMember: GuildMember,
        voiceChannel: VoiceChannel
    ) => Promise<void>;
    onStudentLeaveVC: (
        server: Readonly<AttendingServerV2>,
        studentMember: GuildMember,
    ) => Promise<void>;
    loadExternalServerData: (serverId: string) => Promise<ServerBackup | undefined>;
}
```

<div align='center'>
<b><span style='color: orange'>Your extension need to inherit from the concrete <code >BaseServerExtension</code> class</span></b>
</div>

## Loading Server Extensions

In the `AttendingServerV2.create()` method, find this line:

```ts
const serverExtensions = disableExtensions
    ? []
    : await Promise.all([
        AttendanceExtension.load(guild.name),
        FirebaseLoggingExtension.load(guild.name, guild.id)
      ]);
```

Then add the constructor / async create method.

```ts
const serverExtensions = disableExtensions
    ? []
    : await Promise.all([
        AttendanceExtension.load(guild.name),
        FirebaseLoggingExtension.load(guild.name, guild.id),
        MyAsyncExtension.load(/*... some parameters*/),
        new MySyncExtension(/*... some parameters*/)
      ]);
```

## Server Events

### `onServerInitSuccess`

Called when an `AttendingServerV2` is successfully created.

### `onAllQueueInit`

Called when all the queues inside the server are done rendering and ready to go.

### `onQueueDelete`

When a queue gets deleted using the `/queue remove (queue_name)` command

### `onDequeueFirst`

When a student is dequeued by a helper using the `/next` command.

### `onHelperStartHelping`

When a helper uses `/start`

### `onHelperStopHelping`

When a helper uses `/stop`

### `onServerPeriodicUpdate`

Emitted every 30 minutes by default. You can change this to any value you want inside the `AttendingServerV2.create()` static method.

### `loadExternalServerData`

Called on inside `AttendingServerV2.create()`. Currently, the server will load the first backup provided by any extension. You can also alter this behavior by changing how this function is called inside `AttendingServerV2.create()`.

### `onStudentJoinVC`

Called when a student joins VC through the invite sent after a helper uses `/next`. A voice channel object is guaranteed to exist.

### `onStudentLeaveVC`

Called when a student leaves VC after joining with the invite sent after a helper uses `/next`.

### `onServerDelete`

Called when YABOB is kicked from a server. If your extension maintains an internal state in memory, this is the time to run any necessary cleanup.

# Queue Level Extensions

These extensions are loaded when an instance of `HelpQueueV2` is created.

```ts
interface IQueueExtension {
    onQueueCreate: (
        queue: Readonly<HelpQueueV2>
    ) => Promise<void>;
    onQueueOpen: (queue: Readonly<HelpQueueV2>) => Promise<void>;
    onQueueClose: (queue: Readonly<HelpQueueV2>) => Promise<void>;
    onEnqueue: (
        queue: Readonly<HelpQueueV2>,
        student: Readonly<Helpee>
    ) => Promise<void>;
    onDequeue: (
        queue: Readonly<HelpQueueV2>,
        student: Readonly<Helpee>
    ) => Promise<void>;
    onStudentRemove: (
        queue: Readonly<HelpQueueV2>,
        student: Readonly<Helpee>
    ) => Promise<void>;
    onRemoveAllStudents: (
        queue: Readonly<HelpQueueV2>,
        students: ReadonlyArray<Helpee>
    ) => Promise<void>;
    onQueueRender: (
        queue: Readonly<HelpQueueV2>,
        display: Readonly<QueueDisplayV2>
    ) => Promise<void>;
    onQueuePeriodicUpdate: (
        queue: Readonly<HelpQueueV2>,
        isFirstCall: boolean
    ) => Promise<void>;
    onQueueDelete: (
        deletedQueue: Readonly<HelpQueueV2>
    ) => Promise<void>;
}
```

<div align='center'>
<b><span style='color: orange'>Your extension need to inherit from the concrete <code>BaseQueueExtension</code> class</span></b>
</div>

## Loading Queue Extensions

In the `HelpQueueV2.create()` method, find this line:

```ts
const queueExtensions = disableExtensions
    ? []
    : await Promise.all([
        CalendarQueueExtension.load(
                1, // renderIndex
                queueChannel.queueName
            )
      ]);
```

Then add the constructor / async create method. 

```ts
const queueExtensions = disableExtensions
    ? []
    : await Promise.all([
        CalendarQueueExtension.load(
                1, // renderIndex
                queueChannel.queueName
            ),
        MyAsyncQueueExtension.load(/*params*/, 2), // <- 2 is the renderIndex. This will be the 2nd non-queue embed
        new MySyncQueueExtension(/*params*/, 3) // <- 3 is the renderIndex. This will be the 3rd non-queue embed
      ]);
```

## Sending your own embeds

If you would like your extension to have a custom embed inside a #queue channel, make sure to:
1. Accepts a readonly **`renderIndex`** in the extension's constructor or asynchronous create method.

    - This is assigned to each extension during queue create. With this index, `QueueDisplayV2` will help make sure that all embeds are correctly rendered. If any embed gets accidentally deleted and a queue render was triggered, `QueueDisplayV2` will try to re-render the queue embed and extension embeds using the rendering method your extensions provide.

2. Override the `onQueueRender` method and call the `requestNonQueueEmbedRender`. This will send your embeds to the queue display's memory and will be rendered if no other render is happening.
- If your embed doesn't get rendered, that means your `requestNonQueueEmbedRender` arrived after a recent render. Don't worry, your embed contents are already stored synchronously, so you can use `/cleanup_all` to request another render.

## Queue Events

### `onQueueCreate`

Called when a queue is successfully created, meaning all renderings are complete.

### `onQueueOpen`

Called when a queue is successfully opened.

### `onQueueClose`

Called when a queue is successfully closed.

### `onEnqueue`

When a student joins the queue.

### `onDequeue`

When the 1st student is dequeued.

### `onStudentRemove`

When a students is removed from the queue. Happens when a student chooses to leave the queue using `/leave` or the Leave Button.

### `onRemoveAllStudents`

When everyone in the queue is removed. Happens when a helper uses `/clear (queue)`. This will not trigger onStudentRemove().

### `onQueueRender`

Called when the queue embed starts to re-render. Override this method and use `display.requestNonQueueEmbedRender` and pass in the render index if you want to send your own embeds and let the queue maintain integriy of all embeds.

### `onQueuePeriodicUpdate`

Called every 15 minutes. When a queue is created, it will also be called but with `isFirstCall` set to true.

### `onQueueDelete`

Called when a queue is using `gracefulDelete`, which is triggered by /queue remove (as of right now). If your queue extension maintains an internal state in memory, this is the time to run any necessary clean up procedure. 

# Interaction Level Extensions

This is a special type of extension. Loaded in the `joinGuild` method in `app.ts`.

```ts
interface IInteractionExtension {
    serverMap: Collection<string, AttendingServerV2>;
    commandMethodMap: ReadonlyMap<
        string,
        (interaction: CommandInteraction) =>
            Promise<string | undefined>
    >;
    buttonMethodMap: ReadonlyMap<
        string,
        (interaction: ButtonInteraction, queueName: string) =>
            Promise<string | undefined>
    >;
    slashCommandData: CommandData;
    processCommand: (interaction: CommandInteraction) => Promise<void>;
    processButton: (interaction: ButtonInteraction) => Promise<void>;
}
```

<div align='center'>
<b><span style='color: orange'>Your extension need to inherit from the concrete <code>BaseInteractionExtension</code> class</span></b>
</div>

## Loading Interaction Extensions

In `app.ts`, find this line:

```ts
if (!disableExtension) {
    interactionExtensions.set(guild.id, [new CalendarInteractionExtension(guild)]);
}
```

Then add your extension in the array:


```ts
if (!disableExtension) {
    interactionExtensions.set(
        guild.id, 
        [
            new CalendarInteractionExtension(guild),
            new MySyncExtension(/*params*/)
        ]
    );
}
```

```ts
if (!disableExtension) {
    await interactionExtensions.set(
        guild.id, 
        await Promise.all([
            new CalendarInteractionExtension(guild),
            new MyAsyncExtension.load(/*params*/)
        ])
    );
}
```

## Method Maps

Your extension need to maintain a `commandMethodMap` and/or a `buttonMethodMap`, where the keys are the names of your command's `commandName` or the first word of a button's `customId`. When `app.ts` receives an interaction event, it will invoke the first extension that has the interaction name in its `commandMethodMap` or `buttonMethodMap`.

## `slashCommandData`

These are the objects from `SlashCommandBuilder.toJSON()`. On start up, `app.ts` will post your commands along with all the built in commands to your discord servers. Make sure your command names doesn NOT overlap with any of the built in ones, otherwise Discord API will refuse to post any command.

The built in ones are:

- `queue add/remove`
- `enqueue`
- `next`
- `start`
- `stop`
- `leave`
- `clear`
- `list_helpers`
- `announce`
- `cleanup`

## `processCommand`

This is the entry function of  your command handler. See [Discord.js Guide](https://discordjs.guide/interactions/slash-commands.html#replying-to-slash-commands) on how to build a command handler. YABOB will wait for your command handler to finish but will NOT automatically reply to the user. See the `calendar-command-extension.ts` for an example. There are also utility functions in `src/command-handling/common-validations.ts` for validating command arguments and user roles.

## `processButton`

Similar to `processCommand` but with a button interaction.

# Accessing External Data in Extensions

Extensions at each level are launched with **`Promise.all()`** meaning that extensions that listen to the same event will be started synchronously and YABOB will wait for the last one to finish. To avoid race conditions, we recommend extensions that listen to the same event to NOT WRITE TO the SAME datasource.

# Extensions with Multiple Levels, Managing Internal State

You can use a data object, a state manager class to maintain an **internal shared state**. The calendar extension provides a simple example with the `serverIdCalendarStateMap`.

![session-calendar_diagram](https://user-images.githubusercontent.com/60045212/191892425-04d96295-1247-4efa-ab36-4c553bf6cc8d.png)

- When the queue level extensions are loaded, they will push themselves into the `serverIdCalendarStateMap.listeners` hashmap.

- The command level extension is only responsible for processing the commands, then write to `calendarExtensionConfig` or update the `calendarNameDiscordIdMap`. After the command extension is done updating the state, it will call `onCalendarExtensionStateChange()` for each listener in the `listeners` map. This is a catch-all event for this particular extension, but you can always add more sophisticated ones!
- The queue level extension is only responsible for grabbing events based on the calendar id in `calendar-config.json` then producing the embed based on the calendar title and the contents in `calendarNameDiscordIdMap`.
- The `CalendarServerEventListener` class listens for the server delete event and cleans up the `serverIdCalendarStateMap` for this server.

These 2 levels are loosely coupled with each other. Command level will not directly affect queue-level's behavior, but they share the calendar id and `calendarNameDiscordIdMap` as an internal state.

- None of the other extensions will see or interfere with this state.
