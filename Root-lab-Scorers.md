# Using The App on Shared PCs
Please make your own project (inside a folder). You can do this by hitting `File` > `New Project`. You will then be prompted to name it and choose a save location. Going forward use this project when on the computer by hitting `File` > `Open Project` and navigating to it. 
> NOTE: There's a known issue with opening multiple projects in a row where not everything is reset. I'm working on a fix. If this happens after you've loaded your project, simply close and reopen the application, it will open back up to your project, and everything should be fixed.
---
# How to score

## Reward
You will score approaches to the reward port.
* The Onset frame will be scored as the frame before the initiation of the movement to the reward port.
* The Offset frame will be scored as the first frame where they leave the reward port.

![reward_example](https://github.com/DannyAlas/qt-vid-score/assets/81212794/bc132d51-14c4-401d-843d-b42e11c632ff)

## Shock
You will score a freezing event.
* The Onset frame will be scored as the first frame at the beginning of a freeze event.
* The Offset frame will be scored as the last frame of the freeze event.

![freeze_eaxmple](https://github.com/DannyAlas/qt-vid-score/assets/81212794/0d139183-94b4-4460-bb81-d8bba3e14c06)

# Extras
1. By default, the app will save frames, don't change this.
2. The data will be saved as a `.csv`. Ensure the name has the mouse ID AND whether it's a reward or shock video for future reference.
> Example: `e78-shock.csv`
3. After you save your data file, upload the file itself to Google Drive Emily dopamine > Video Scoring Data Files.
4. Also copy your 2 columns of data (the Onset and Offset columns) from the saved file into the video scoring master sheet in the appropriate spot. Make sure it's in two columns and the numbers generally match what you have in your csv, basically just checking it didn't get messed up in any way.
5. Lastly, go to the first sheet in the video scoring master sheet and click DONE for that file.