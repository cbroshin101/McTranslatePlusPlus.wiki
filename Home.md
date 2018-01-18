Welcome to the McTranslatePlusPlus wiki!

# Directory

## User Setup

### For use with a Minecraft server running CraftBukkit/Bukkit/Spigot/PaperSpigot

1 - Drag the 'mctranslate.jar' into your '/plugins' folder, as well as the 'mctranslate_lib' folder.

2 - Within the 'config.yml' located in the McTranslatePlusPlus plugin folder, change the value of the Google API key to whatever your Google API Key is. A video is located at the bottom of the page if you need help creating one.

3 - After launching the server once, under 'translate.api_key'an API key will be provided. Provide this to other plugins that will use translation that hook into this plugin.

Note: If the 'config.yml' file fails to load or the 'api_key' cannot be loaded, the API key will be reset, and you will have to provide the new credentials to all the plugins that utilize the plugin's libraries.

## Code setup (With a Minecraft Server)

### Steps

1 - Add the jar for this artifact into your class path.

2 - Store an object (Preferably in your Main.java/App.java) with the Object type 'McTranslate
