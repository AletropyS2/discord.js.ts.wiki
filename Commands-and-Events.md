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