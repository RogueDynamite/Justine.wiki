# Introduction

This page explains how to add in new commands into Justine.

## The Bot Flow

Before we get to explaining code wise how to add in new commands, it's important first to understand on a high level how commands to Justine are issued. Since Justine operates entirely on Functions as a Service (FaaS), she does not use a gateway connection. All commands sent to the bot must be sent through Discord's slash command system. Slash commands operate using something Discord calls an *interaction*. An interaction contains the command sent to the bot, the parameters the user sent with the command, and other metadata that may help process the command such as the user who invoked it. A full list can be found [here](https://discord.com/developers/docs/interactions/slash-commands#interaction).

After the interaction is verified to have come from Discord, Justine attempts to find a command that matches the name in the interaction. If no command is found, then she reports an error and exits. Otherwise, she invokes what is called the *Interaction Handler*. This is simply a function that takes in an interaction and returns an *interaction response*. This interaction response can be as simple as a message with some content or have embeds with images. A full list of things that can be added to an interaction response can be found [here](https://discord.com/developers/docs/interactions/slash-commands#interaction-response). After the Interaction Handler returns an interaction response, Justine then gives that response back to Discord to be shown to the user.

## Interaction Handler

### Definition

From this flow, the main thing to worry about when creating new commands is creating a Interaction Handler. The `InteractionHandler` type is defined in `src/discord/utils.ts` as the following:

```Typescript
export type InteractionHandler = (interaction: Interaction) => InteractionResponse | Promise<InteractionResponse>
```

As expected, it is simply any function that accepts an `Interaction` and gives back either the `InteractionResponse` directly or a promise that resolves to one. The promise helps support commands that can run asynchronously (such as ones that contact an API in the middle) which improves performance. We recommend making Interaction Handlers asynchronous whenever possible.

### Interaction Handler Flow

In a typical Interaction Handler, there is a 4 step flow:

 - Get the arguments to the command (if there are any).
 - Check the arguments for any errors. Type checking is not required since it is reasonable to assume Discord will give the types as defined. However, any other error is fair game to check for.
 - Perform the command logic.
 - Create an `InteractionResponse` with the desired output.

This simple process supports a whole host of commands and is demonstrated in an example in the file `/src/commands/random.ts`.

### Getting the Arguments

By default, Discord returns arguments in an array of `ApplicationCommandInteractionDataOption` objects. These objects basically contain the parameters and the values that the user entered into the command. For some reason, Discord does not guarantee that the array will be ordered in any meaningful way, which makes it hard to work with. So to make things easier, there is a function called `convertOptions` in `/src/discord/utils.ts` that takes in this array and converts it to an object that maps the names of the parameters to their `ApplicationCommandInteractionDataOption`. This makes it easier to get the values from the arguments and store them into variables. An example of how to do this can be found in `/src/commands/random.ts`.

### Throwing Errors

In Interaction Handlers, it is perfectly acceptable to throw errors. A try/catch block in `/functions/discord.ts` is ready to have the bot report them. When an error is thrown, the interaction is responded to with a hidden response that contains the error message. The specific message depends on the type of error that is thrown, so when making errors, make sure to choose the right type. The common types of errors are defined in `/src/utils/errors.ts`. Another thing to note is that punctuation and capitalization are not required (nor are they encouraged) since the try/catch block already adds it. To keep things clean, don't add those to your error messages.

## Registering The New Command

### Creating The Command

Now that you have created an Interaction Handler, how exactly does Justine register it with Discord? This is through a `SlashCommandInfo` object which lists the parameters and their types. This object mimics the JSON parameters to the [Create Global Application Command](https://discord.com/developers/docs/interactions/slash-commands#create-global-application-command) endpoint and is exactly what is sent when the command is created. While you won;t export this directly in code, every command is required to make one in order to register with the bot. An example of how to create one can be found in `/src/commands/random.ts`.

### Giving The Bot The Information

Now that you've specified the arguments to your command and created the logic behind it, we must now tell Justine that the command exists. The way this is done by exporting a `CommandInfo` object. A `CommandInfo` object contains two things; a `SlashCommandInfo` object and a reference to the Interaction Handler that performs the command. Once this object is exported, you will then need to create an entry for it in the `nameToCommand` object in `/src/commands/index.ts` which maps command names to their `CommandInfo` object as the name suggests. The key for the name in this object must match the name of the command, otherwise Justine won't be able to find it. See the file itself for some examples of how to add to it.

After that, you're done! Your new command has been seen by the bot and will automatically be registered onto Discord within an hour of the bot being rebuilt.