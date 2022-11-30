# How to Install?

Download the **Discord.TS** from [releases](https://github.com/AletropyS2/discord.ts/releases) tab.

Export the folder into your source folder, now you able to use Discord.TS

# Setup your bot

First of all, you want to create a `TSClient` variable, you can pass the default options like from default Client of discord.js
```ts
const client = new TSClient({
   intents: ["Guild"]
});
```

Now you are able to initialze the bot with the `Initialize()` function, you can pass two parameters for it

```ts
client.Initialize(token?, paths?);
```

`token` is an optional argument, if you pass nothing, it will search for `DISCORD_TOKEN` key on your environment variables.
`paths` are an object with optional paths of where your commands will be.

```ts
client.Initialize(process.env.DISCORD_TOKEN, { commandsPath: "./Commands" });
```

If everything is fine you can run your .ts file and see `( DISCORD.TS | INFO) -> Logged as in {bot-tag}` on your console!

Congratulations, you created your first bot with Discord.TS

