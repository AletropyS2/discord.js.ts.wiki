# Creating Commads

Creating commands is very simple, just add a new file in your commands path, configured on Bot Setup tab.

Let´s create a ping command.

`ping.ts`
```ts
export default {
   data : new SlashCommandBuilder()
   .setName("ping")
   .setDescription("Replies with the bot ping"),
   run: async(client, interaction) => {
      const embed = new EmbedBuilder()
      .setTitle("Ping")
      .setDescription("Pong 🏓!")
      .setColor(Colors.Gold);

      await interaction.reply({ embeds: [embed], ephemeral: true });
   }
}
```

`data` is a `SlashCommandBuilder` argument that you need to pass to build your command.

`run` is an `Function => Promise<void>` argument, it will give you two arguments, one ´TSClient´ and one `CommandInteraction` to work with.

# Creating Events

Creating events is as simple as creating commands.
`ready.ts`
```ts
export default {
   name: "ready",
   once: false,
   run: async(client) => {
      ClientLog.Info("Bot is Ready!");
   }
}
```

`name` is the name of the event that discord.js will use.

`once` is an boolean that specify if the event will occurs just one time.

`run` is an `Function => Promise<void>` that will pass as many arguments the event has, it can variate.

# Creating Buttons
To create buttons is the same pattern, but has some things a bit different

`button.ts`
```ts
export default {
   uniqueId: "button",
   run: async(client, button) => {
      button.reply("You clicked a button!");
   }
}
```

`uniqueId` Is the customId setted when creating a button

## Custom Tags
When creating a button you can istead use a `String` you can use an `Array<string>` on `uniqueId`.

Using an array, every id in that array will be called to this archive.

### Dynamic customId for unique file

When creating a button you can use the syntax `$_<value>_` for referencing dynamic buttons to an unique file

Example:
```ts
new ButtonBuilder()
.setCustomId(`$_example_-${interaction.user.id}`
.setLabel("Click Me!")
.setStyle(ButtonStyle.Primary);
```

button.ts
```ts
export default {
   uniqueId: "example",
   run: async(client, button) => {
      const id = button.customId.replace("$_example_", "");
   }
}
```

The `<value>` field must be the id on any button file.