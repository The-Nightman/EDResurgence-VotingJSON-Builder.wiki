# How to use the JSON builder

## Accessibility and Settings
The first step when using the JSON builder will probably be your settings, the settings menu can be found as a white gear in the top right of the window. Here you will be able to select your background option, adjust volume settings in the app, enable or disable high contrast text options and enable or disable advanced options in the future when implemented.

<details>
  <summary>Show image</summary>

![Image showing the white settings menu button icon highlighted in a red square in the top right of the window](https://github.com/The-Nightman/EDResurgence-VotingJSON-Builder/assets/102193772/5405ff4c-817c-4251-bf49-2ccb5118a8b1)

</details>

## Opening your Maps and Game types data
In order to use the JSON builder you are required to open your Map and Game type variants data to populate the app, these should be located in the `game_variants` and `map_variants` folders at `Your_ElDewrito_Install_Location\ElDewrito\data\`. You can open your Maps and Game variants data with the following steps:

1. Click the `Open...` button in the top left of the window and then click the `Open Folder` button from the drop-down highlighted in red.

2. Select your `data` folder inside your ElDewrito install location or another folder containing your Maps and Game variant data as long as they are in their respective `game_variants` and `map_variants` folders inside the target folder.

3. To view the opened Map and Game variant data open the sidebar with the grey arrow button on the right side of the window in the center.

<details>
  <summary>Show images</summary>

1.
![Image showing the `Open...` button and drop-down containing the `Open Folder` button highlighted in a red square in the top left of the window](https://github.com/The-Nightman/EDResurgence-VotingJSON-Builder/assets/102193772/e1d9b92b-7767-4a48-b8bb-417ce0ddb527)

3.
![Image showing the opened maps and game variants data in the app sidebar](https://github.com/The-Nightman/EDResurgence-VotingJSON-Builder/assets/102193772/c71f3006-eeda-4f86-bbf4-4f68c3cad2b3)

</details>

## Creating new Types
After opening your Map and Game data you will now be able to create new Types to play on your server, to create a new Type form click the `+add type` button at the bottom of the app, the button will always be at the bottom below the Type forms.

<details>
  <summary>Show image</summary>

![Image showing the add type button highlighted in red](https://github.com/The-Nightman/EDResurgence-VotingJSON-Builder/assets/102193772/568d91cb-9e66-4e37-bcd4-105d8c867199)

</details>

After adding the new Type form you will now need to add your selected gamemode, modpack, the chance of the type appearing in voting options, the server commands to apply during the match and the server commands to apply after the match ends and finally the maps to play.

1. $\color{red}{\textsf{Variant settings}}$: 
    * Select the gamemode variant to play
    * Select the modpack to play with the gamemode
    * Set the random chance weight of the type appearing in voting options

2. $\color{rgb(0,162,232)}{\textsf{Server commands}}$: 
    * Select the server commands to apply during the match (e.g. Sprint, Unlimited Sprint, The Number Of Teams, Emotes etc)
    * Select the server commands to after the match ends (These are the same options as prior, this is usually used to reset commands applied during the match)

3. $\color{yellow}{\textsf{Maps}}$: 
    * Select the maps to play with the gamemode, these are seperated into: Vanilla Maps (the base-game maps), Mod Base Maps (the built-in maps contained within the selected modpack) and Your Maps (custom map variants created in forge).

3. $\color{orange}{\textsf{Save and Delete buttons}}$: 
    * To save a gamemode to play to your JSON data you will need to click the save button in the top right of your Type form, any changes applied after this requires you to click the save button again.
    * Should you at any point decide to outright remove a gamemode from the JSON data and delete the Type form you should click the delete button (trash can icon) in the top right of the Type form and to the left of the save button.


<details>
  <summary>Show image</summary>

![Image showing the type form inputs and buttons highlighted](https://github.com/The-Nightman/EDResurgence-VotingJSON-Builder/assets/102193772/3c7f7967-0dcb-47bb-ba0d-7899bd75ff82)


</details>