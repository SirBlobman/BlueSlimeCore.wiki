With BlueSlimeCore, you can create commands.

Available Classes:
- `Command`
- `PlayerCommand`
- `ConsoleCommand`

To create a custom command, you just need to create a new class file.
You can see an example in the source for the core plugin:

[CommandSirBlobmanCore Example](https://github.com/SirBlobman/BlueSlimeCore/blob/main/core/src/main/java/com/github/sirblobman/api/core/command/sirblobmancore/CommandSirBlobmanCore.java)

Custom commands can have sub commands and custom permission nodes. BlueSlimeCore will automatically tab-complete sub commands and check permissions when necessary. There are also some built-in methods in the command classes for giving items, checking targets, and parsing numbers from arguments.
