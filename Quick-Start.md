![scoring](https://github.com/DannyAlas/qt-vid-score/assets/81212794/46506ce4-3621-4163-85a8-f12182fa3500)

This guide will walk you through the basics of using Video Scoring.

## Creating a new project

Open **Video Scoring** and create a new project by pressing the `Create Project` button or navigating to `File --> New Project`. 

![empty_projects](https://github.com/DannyAlas/qt-vid-score/assets/81212794/5f0515d3-2f5e-4168-927f-7e9de889d834)

A new window will open. Here you can set the `Project Name`, the `Project Scorer`, and the `Project Location`.

![create_project](https://github.com/DannyAlas/qt-vid-score/assets/81212794/1a39c799-a2de-4c1c-8067-259cf76b6bab)

Once you have set the project name, scorer, and location, press the `Create Project` button. You will then see the project appear in the `Projects` view. Double-click on the project to open it.

![populate_project](https://github.com/DannyAlas/qt-vid-score/assets/81212794/802ddd80-39a5-4843-b975-f80ddfd946a1)

## Importing

Now that the project is ready, let's start adding something to score. Navigate `File --> Import --> Import Video` and select the video you want to score (See [Supported Video Formats](#supported-video-formats)).

![import_video](https://github.com/DannyAlas/qt-vid-score/assets/81212794/e211dfef-9a6d-45a5-888e-e5811efea067)

## Playing the Video

![video_panel](https://github.com/DannyAlas/qt-vid-score/assets/81212794/c80fe998-b290-458c-a290-04bcbece8f30)

Now that you have imported a video, you can play it. Use the `Playback Controls` (see [Video Controls](#video-controls)) to play, pause, and seek through the video. You can also use the Keyboard Shortcuts (see [Keyboard Shortcuts](#keyboard-shortcuts)) to control the video and the Timeline (see [Timeline](#Timeline)).

## Scoring

![scoring](https://github.com/DannyAlas/qt-vid-score/assets/81212794/baedccde-1483-4050-9eb7-453e1c83df03)

Simply press the `Save Timestamp` key (`S` by default) to begin scoring; see [Keyboard Shortcuts](#keyboard-shortcuts) to navigate and score the video. By default, when you press the `Save Timestamp` key, the behavior onset will be set to the current frame, and the offset will follow the `Playhead` (See [Video Panel](#video-panel)). You can also set the onset and offset by clicking on the `Timeline Ruler` (See [Timeline Panel](#timeline-panel)). The behavior will be added to the `Track to Save On` (see [Timeline](#timeline)).

## Exporting

You can export the data as a `*.csv` file for easy use in other programs. To do so, you may use the `Export Timestamps` button (see [Timestamps Panel](#timestamps-panel)) or navigate to `File --> Export Timestamps`. The file will contain the following columns:
| Onset | Offset | Unsure |
| ----- | ------ | ------ |
| Onset frame number | Offset frame number | True if unsure, False if sure |

> [!NOTE]
> Both the `Export Timestamps` button and the `File --> Export Timestamps` menu item will export the timestamps for the currently visible track in the `Timestamps Panel` (see [Timestamps Panel](#timestamps-panel)).

## Video Panel

![video_panel](https://github.com/DannyAlas/qt-vid-score/assets/81212794/fc98aa96-1518-4277-8c09-009ca9fab49e)

Here you will see the video you imported. You can play, pause, and seek through the video. You can also change the playback speed.

### Video Controls

![video_panel_areas](https://github.com/DannyAlas/qt-vid-score/assets/81212794/65ee01d5-f96a-433c-b08b-46f69d420265)

1. **Frame Rate** - This shows the frame rate of the video. This is the number of frames per second. For example, a frame rate of 30 means that there are 30 frames per second. Videos are recorded at a specific frame rate. This is usually 30 frames per second, but it can be different. Videos will open up with the playback frame rate set to the frame rate of the video. You can change the playback frame rate with the `Z` and `X` keys by default  (see [Keyboard Shortcuts](#keyboard-shortcuts)).

2. **Video Settings** - This button opens up the video settings window. Here, you can view and modify various video settings. See [Video Settings](#video-settings) for more information.

3. **Playback Controls** - These buttons allow you to play, pause, and seek through the video.

4. **Frame Counter** - This shows the current frame number.

5. **Marker Buttons** - These buttons allow you to set the marker start and end points. See [Markers](#markers) for more information.

6. **Loop Button** - This button allows you to loop the video between the marker start and end points. See [Markers](#markers) for more information.

7. **Aspect Fill Button** - This button allows you to toggle between aspect fill and aspect fit. See [Aspect Fill](#aspect-fill) for more information.

## Timeline Panel

![timeline_panel](https://github.com/DannyAlas/qt-vid-score/assets/81212794/e35566be-17bd-4e49-aab0-bc1018750a5a)

The timeline is where you will see the tracks and behaviors you are scoring. You can add, remove, and modify them here. You can also seek through the video here.

### Timeline Areas

![timeline_panel_areas](https://github.com/DannyAlas/qt-vid-score/assets/81212794/b9cb9e84-d1a5-4c25-9691-b8b32cbd08f7)

1. **Timeline ruler**. This area contains the playhead and shows the position of frames (or times) within the Timeline. Left-clicking in the timeline ruler will move the Playhead, seeking to that position.

2. **Timeline** - Here, you will see tracks and their assciated behaviors. You can add, remove, and reorder tracks. You can also add, remove, and reorder behaviors. You can also zoom in and out of the timeline by holding `Alt` scrolling with the mouse wheel.

3. **Timeline Scrollbar** - This scrollbar allows you to move through the timeline. You can also move through the timeline by scrolling with the mouse wheel.

4. **Timeline Toolbar** - This area contains the tools and the timeline. Currently, you can select the current `Track to Save On` and weather to `Show` frames or times in the timeline ruler.  

5. **Playhead** - The playhead shows the current position in the timeline. Dragging the playhead will seek to that position. The playhead can also be moved by clicking in the timeline ruler

## Behaviors

![behaviors](https://github.com/DannyAlas/qt-vid-score/assets/81212794/1a2af71a-6f49-4987-ba85-e7cca4b0ff4d)

Behaviors are the things you are scoring. For example, if you are scoring a mouse, you might have behaviors like `Grooming`, `Rearing`, `Freezing`, etc. Behaviors are organized into tracks. For example, you might have a `Grooming` track, a `Rearing` track, and a `Freezing` track. You can add, remove, and reorder behaviors and tracks. 

> [!NOTE]
> Behaviors currently have two states: `Sure` and `Unsure`. `Unsure` behaviors are shown with a yellow border. By default, when a behavior is saved using the `Save Timestamp` key it will be saved as a `Sure` behavior. You can save an `Unsure` behavior by using the `Save Unsure Timestamp` key by default, `Shift + S` (see [Keyboard Shortcuts](#keyboard-shortcuts)). The *Surity* of a behavior can also be changed by right-clicking on the behavior and selecting `Set Sure/Unsure`.

## Timestamps Panel

![timestamps_panel](https://github.com/DannyAlas/qt-vid-score/assets/81212794/dd3a876a-e6b1-4019-bead-0b0d1b9fd4dd)

This panel shows the onset and offset of the timestamps you are currently scoring. It is simply a different way to visualize the current `Track to Save On` in the timeline.

### Timestamps Areas

![timestamps_panel_areas](https://github.com/DannyAlas/qt-vid-score/assets/81212794/45c1824c-45ad-423c-b89b-5f114c3c9e41)

1. **Save Timestamp Button** - This button will allow you to save the currently visible timestamp as a `*.csv` file. See [Exporting](#exporting) for more information.

2. **Track Dropdown** - This dropdown allows you to select the track from which to show timestamps. By default, the current `Track to Save On` is selected.

3. **Refresh Button** - This button will refresh the timestamps shown in the panel. This is if complex changes have been made to the timeline and the timestamps are not updating. (This should be fixed in future versions)

4. **Timestamps** - This area shows the behavior timestamps for the selected track. The onset and offset are for each behavior are shown in the first and second columns, respectively. The colored timestamps indicate an `Unsure` behavior. See [Behaviors](#behaviors) for more information.

## Settings

![settings_panel](https://github.com/DannyAlas/qt-vid-score/assets/81212794/d779b6c2-87a1-4de4-b1b9-7f357b217e1c)

The settings window allows you to modify various settings in Video Scoring. You can open the settings window by navigating to `Edit --> Settings` or `View --> Panels --> Settings`. There are many settings that can be modified, but the most important ones are located in the `Key Bindings` and `Project Settings` Tabs.

### Settings Areas

![settings_panel_areas](https://github.com/DannyAlas/qt-vid-score/assets/81212794/6fb8f65d-fa58-4d72-9c76-939d459e25a2)
1. **Search Bar** - This allows you to search for a specific setting, highlighting the setting if found matching the search query.

2. **Tabs** - These tabs allow you to navigate between the different settings.

3. **Settings** - This area contains the settings for a given tab. You can modify most settings, though some are read-only such as the `UID` value, which is there for informational purposes.

## Keyboard Shortcuts

To be as efficient as possible, Video Scoring has many keyboard shortcuts. You can view and modify the keyboard shortcuts in the settings window (see [Settings](#settings)). Key bindings are attached to projects. This means that you can have different key bindings for different projects. (Importing key bindings is being worked on)

### Default Key Bindings

| Name                                      | Keybinding             | Explanation                                                                        |
|-------------------------------------------|------------------------|------------------------------------------------------------------------------------|
| Exit                                      | Q                      | Quits the program and ensures all timestamps are saved to a file.                  |
| Help                                      | H                      | Opens the help Wiki                                                                |
| Save Timestamp                            | S                      | Set's the Onset/Offset of a behavior (See [Behaviors](#behaviors)).                |
| Save Unsure Timestamp                     | Shift+S                | Set's the Onset/Offset of a behavior as `Unsure` (See [Behaviors](#behaviors))     |
| Show Stats                                | T                      | Displays current program statistics                                                |
| Undo                                      | Ctrl+Z                 | Reverts the last action taken, allowing for correction of mistakes.                |
| Redo                                      | Ctrl+Shift+Z           | Reapplies the last action that was undone.                                         |
| Toggle Play                               | Space                  | Toggles between pausing and playing the video or track.                            |
| Seek Forward Small Frames                 | D                      | Moves the video forward by a small, predefined number of frames.                   |
| Seek Back Small Frames                    | A                      | Moves the video backward by a small, predefined number of frames.                  |
| Seek Forward Medium Frames                | Shift+D                | Moves the video forward by a medium, predefined number of frames.                  |
| Seek Back Medium Frames                   | Shift+A                | Moves the video backward by a medium, predefined number of frames.                 |
| Seek Forward Large Frames                 | P                      | Moves the video forward by a large, predefined number of frames.                   |
| Seek Back Large Frames                    | O                      | Moves the video backward by a large, predefined number of frames.                  |
| Seek to First Frame                       | 1                      | Navigates directly to the first frame of the video or track.                       |
| Seek to Last Frame                        | 0                      | Navigates directly to the last frame of the video or track.                        |
| Increase Playback Speed                   | X                      | Increases the playback speed incrementally.                                        |
| Decrease Playback Speed                   | Z                      | Decreases the playback speed incrementally.                                        |
| Increment Selected Timestamp by Seek Small| Down                   | Moves the selected timestamp forward slightly.                                     |
| Decrement Selected Timestamp by Seek Small| Up                     | Moves the selected timestamp backward slightly.                                    |
| Increment Selected Timestamp by Seek Medium| Shift+Down            | Moves the selected timestamp forward by a medium interval.                         |
| Decrement Selected Timestamp by Seek Medium| Shift+Up              | Moves the selected timestamp backward by a medium interval.                        |
| Increment Selected Timestamp by Seek Large| Ctrl+Down              | Moves the selected timestamp forward by a large interval.                          |
| Decrement Selected Timestamp by Seek Large| Ctrl+Up                | Moves the selected timestamp backward by a large interval.                         |
| Move to Last Onset/Offset                 | Left                   | Navigates to the last onset/offset in the timeline.                                |
| Move to Next Onset/Offset                 | Right                  | Navigates to the next onset/offset in the timeline.                                |
| Move to Last Timestamp                    | Shift+Left             | Navigates to the previous timestamp in the timeline.                               |
| Move to Next Timestamp                    | Shift+Right            | Navigates to the next timestamp in the timeline.                                   |
| Select Current Timestamp                  | Enter                  | Selects or highlights the timestamp at the current video frame.                    |
| Delete Selected Timestamp                 | Delete                 | Deletes the currently selected timestamp from the timeline.                        |
| Set Marker In                             | U                      | Sets onset (start) for the marker.                                                 |
| Set Marker Out                            | I                      | Sets offset (end) for the marker.                                                  |
            