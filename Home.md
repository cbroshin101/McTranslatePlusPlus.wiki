Welcome to the McTranslatePlusPlus wiki!

# Directory

### [Video Tutorial](https://github.com/cbroshin101/McTranslatePlusPlus/wiki#video-tutorial)

### [Dependencies](https://github.com/cbroshin101/McTranslatePlusPlus/wiki#dependencies-1)

### [User Setup](https://github.com/cbroshin101/McTranslatePlusPlus/wiki#code-setup-with-a-minecraft-server)

### [Code Setup (With a Minecraft Server)](https://github.com/cbroshin101/McTranslatePlusPlus/wiki#code-setup-with-a-minecraft-server)

## Video Tutorial
[Github can't display videos, watch is through spigot here.](https://www.spigotmc.org/resources/52160/)

## Dependencies
[https://www.dropbox.com/s/6q8snsy6yrdjt25/mctranslateplusplus_lib.zip?dl=1](https://www.dropbox.com/s/6q8snsy6yrdjt25/mctranslateplusplus_lib.zip?dl=1)

## User Setup

### For use with a Minecraft server running CraftBukkit/Bukkit/Spigot/PaperSpigot

1 - Drag the 'mctranslate.jar' into your '/plugins' folder, as well as the 'mctranslate_lib' folder.

2 - Within the 'config.yml' located in the McTranslatePlusPlus plugin folder, change the value of the Google API key to whatever your Google API Key is. A video is located at the bottom of the page if you need help creating one.

3 - After launching the server once, under 'translate.api_key'an API key will be provided. Provide this to other plugins that will use translation that hook into this plugin.

Note: If the 'config.yml' file fails to load or the 'api_key' cannot be loaded, the API key will be reset, and you will have to provide the new credentials to all the plugins that utilize the plugin's libraries.

## Code Setup (With a Minecraft Server)

### Steps

1 - Add the jar for this artifact into your class path.

2 - Store an object (Preferably in your Main.java/App.java) with the Object type 'McTranslate' (Must be accessible wherever you want to translate any item.) Also create a String called 'api_key' and create a getter and setter for the variable. 

`public static McTranslate translate;`

`private String api_key;`

4 - Declare the function with the plugin and set 'translate' to the new Object.

`translate = new McTranslate(this.getPlugin(), this.getApiKey());`

5 - To translate a string on runtime, and not save it to a file, use the method below:

`translate.translateRuntime(String message, McLang source, McLang target);`

6 - To get and set a string for a specific language to your 'lang_FR.yml' file from english for example, use the methods below:

`translate.translateToFile("Messages.hello", "Hello", McLang.EN, McLang.FR);`

`Output in file -> Messages.hello : Bonjour`

`translate.getTranslationFromFile("Messages.hello", McLang.FR);

`Returns -> "Bonjour" as String`