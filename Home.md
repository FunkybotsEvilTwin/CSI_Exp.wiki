Welcome to the CSI Exp wiki! CSI is the Control Surface Integrator extension for Reaper. The "Exp builds" are essentially beta/test builds of new features, fixes, and improvements.

This Wiki will be used as a draft space to explain features exclusively in CSI EXP Builds, which will eventually get copied and pasted over to the main CSI wiki when appropriate.

---

# Changes in Current Exp Builds

## New ToggleFolderView, TrackEnterFolder, and ExitCurrentFolder Functionality

ZeeByeZon has introduced a new "drill-down" mode for alternative folder navigation. To use this feature:

1. Assign `ToggleFolderView` to a button and trigger it.
   - This will show all tracks routed directly to the master, hiding any folder children.
   - Unlike the existing Folder zone, other top-level tracks remain visible on the surface.

Example 1:
```
Zone Home

    Enter     ToggleFolderView
    Cancel    ExitCurrentFolder
```

2. Use the `TrackEnterFolder` action on any folder parent track to drill down into that folder.
   - In this mode, the parent track itself will not be visible.
   - To navigate out of the folder, use the `ExitCurrentFolder` action.

Example 2:
```
Zone Track

    Select|                  TrackEnterFolder HoldDelay=1000
```

## Fixes for Surface Follows Track Selection, ToggleScrollLink, and ScrollLink

Various fixes have been made to the `Surface follows track selection` feature, as well as to `ScrollLink` and `ToggleScrollLink`. These improvements address previous inconsistencies and should provide more reliable navigation.


### Debugging Code
Gaabora's added zone debugging code. If there are any typos in your zone files, legacy actions or properties, or incorrectly configured actions, you'll see a ReaConsole window pop up at launch advising you of the errors. 

Do not ignore these, but rather, locate the error and correct it. Contributor: gaabora
![image](https://github.com/user-attachments/assets/8e24c596-b29d-492f-a629-eddfdf3dac02)

---

### HoldDelay and HoldRepeatInterval Properties Now Work Together
You can now combine the `HoldDelay` Property with `HoldRepeatInterval` interval property. Using both together will ensure that the HoldRepeatInterval waits for the HolDelay length before repeating the action. Contributor: gaabora

---

### Fixes for legacy Hold Modifier and SetHoldTime
The Hold modifier was reintroduced, along with fixes for SetHoldTime. This is in addition to the HoldDelay property. Contributor: gaabora

---

### Fix for SetLatchTime
SetLatchTime also received fixes. Contributor: gaabora

---

### Zone Deactivation Fix
This fixes an issue where deactivation was running on all zones, not just the active ones. Contributor: gaabora

---

### Fix for Reaper Crashes With Some Actions
The following actions should no longer crash Reaper. Instead, CSI should essentially silently reload itself after running these actions. Contributor: gaabora
```
Reaper 41743    // Refresh all surfaces
Reaper 40023    // Open new project
Reaper 40025	// Open project
Reaper 40860    // Close current project tab
Reaper 46000    // Insert track from template
```

---

### New Actions: TrackSendStereoMonoDisplay and TrackReceiveStereoMonoDisplay
Welcome ZeeByeZon as a first-time contributor! These new actions will show stereo/mono state for sends/receives. Contributor: ZeeByeZon 
```
Zone SelectedTrackSend

    Shift+DisplayLower|     TrackSendStereoMonoDisplay   
```

```
Zone SelectedTrackReceive

    Shift+DisplayLower|     TrackReceiveStereoMonoDisplay   
```

---

### New Action: TrackRecordArmDisplay 
And another display action from a first-time contributor, profittlich! This one will show the text "ARM" for any Record Armed tracks, or blank if not armed. Why do we need this when TrackRecordArm already displays the arm state? Some surfaces like the Faderport8/16 don't have dedicated Arm buttons with feedback, so this allows the information to at least be displayed as text. Contributor: profittlich
```
Zone Track
  ScribbleStripMode Mode=0 // default mode -> 3 lines + valuebar
  
  ScribbleLine1_|          TrackNameDisplay
  ScribbleLine2_|          TrackVolumeDisplay
  ScribbleLine3_|          NoAction
  ScribbleLine4_|          TrackPanDisplay
  Shift+ScribbleLine4_|    TrackRecordArmDisplay 
```

---

### CLAP, AU, JSFXParam Format Mapping Improvements!
Migrated the TrackFX_Param API calls to the ParamNormalized calls. This should improve, or entirely resolve, issues when mapping stepped CLAP, AU, and JSFXparams. This should also resolve the issue with JSFXParams with negative values failing. Contributor: Funkybot

---

### New Feature: Free Form Text in FX Learn
The Advanced Param Edit window has received a new Free Form Text box. This is useful for adding comments, color instructions, and/or properties (e.g. Feedback=No) to your FX Zones while learning. Contributor: Funkybot

![image](https://github.com/user-attachments/assets/4aff2c93-3924-4d7e-9673-4fb5b87835a1)

---

### Step Size = 1 now defaults to 0.5 (instead of 0.1)
If a Step Size of 1 is selected in the Learn window, the default value that gets written to the zone has changed from 0.1 to 0.5. In most cases, a Step Size of 1 indicates a user is trying to "Reset" a parameter assigned to a press widget, and in those instances, 0.5 is the most common value by far. Contributor: Funkybot

---

### Minor Cosmetic Fixes
Minor cosmetic changes throughout.