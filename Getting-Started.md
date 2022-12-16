Hey! So you want to develop TerrariaChatRelay things? Wowzers! We can do help you do that!!!! Let's begin. 😎

TerrariaChatRelay (TCR) is a double cheeseburger, 10 piece chicken nugget- Omg. That's my McDonald's order. 

TerrariaChatRelay (TCR) is a cross-platform plugin with the ability to route text from any chat platform (you can program) to Terraria.

Currently, TShock and TModLoader (TML) are the two frameworks that are supported. These frameworks share .NET 6 SDK as a foundation.

# Initial Setup
To work with TCR, you will need an IDE, .NET6 SDK, Git, a copy of the source code, and the game to debug with. Each installation below has their own guide and/or wizard 🧙‍♂️ to help you through the process.

## Requirements
* [Visual Studio 2022](https://visualstudio.microsoft.com/vs/community/) (Community is fine)
* [Install .NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0)
* [Git to pull source code](https://desktop.github.com/)
* [TModLoader](https://store.steampowered.com/app/1281930/tModLoader/) for TML development
* Cookies to snack on while waiting 🍪

# First Steps
## Understanding the File Hierarchy
Once you have installed all the necessary software, we can open up the TCR folder and get started. 

In the root of the folder, you will notice two separate solutions. 
* TerrariaChatRelay-TShock.sln
* TerrariaChatRelay-TModLoader.sln 

Nice.

These two solutions each have their own .csproj files separated by TShock and TML. Even though they're split by frameworks, it's important to note the similarities and differences between them.
* TCR.Core .csproj both share the same exact files for TShock/TML
* TCR.Discord .csproj both share the same exact files for TShock/TML
* TCR.Adapter .csproj both have similar file structures, but are very different

The key differences in the csproj files are their dependencies. Some specific dependencies are required to allow them to compile for their specific framework.

While it isn't important to know the application layers, it could help you understand how to develop easier and faster!

[Understanding the Application Layers](Application-Layers)

# Guided Examples
## [Creating a Command](https://github.com/xNarnia/TCR-TerrariaChatRelay/tree/master/Examples)
A simple TCRPlugin skeleton to get you started on adding commands to your TCR! 
## Adding a ChatClient
## Working with Adapters