Welcome to the CSI Exp wiki! CSI is the Control Surface Integrator extension for Reaper. The "Exp builds" are essentially beta/test builds of new features, fixes, and improvements.

This Wiki will be used as a draft space to explain features exclusively in CSI EXP Builds, which will eventually get copied and pasted over to the main CSI wiki when appropriate.

---

# Changes in Current Exp Builds

## New: ClipDetection=Precise Property

If you’re using the `MCUVUMeter` or `QConMasterVUMeter` widgets, there’s a new `ClipDetection=Precise` property. By default, fast transient peaks that cause a clip may not always be reported on the control surface. Enabling `ClipDetection=Precise` gives you much more accurate clip detection. **Note:** If you have Reaper’s Meter Preference for "Sticky Clip Indicators" enabled, this property will override it—clip indicators will automatically clear.  

```
Zone Track

    VUMeter|                 TrackOutputMeterMaxPeakLR ClipDetection=Precise
```

Contributors: jrauber.av (concept), Roy, funkybot.

---

## New Actions: TracksSolo, TracksMute, TracksRecordArm with 'Quick Group' Behavior

The standard CSI actions `TrackSolo`, `TrackMute`, and `TrackRecordArm` affect only the channel where the action is triggered, regardless of track selection (i.e. "unique" behavior). These "single" actions remain unchanged.

New plural actions—`TracksSolo`, `TracksMute`, and `TracksRecordArm`—are now available to match Reaper’s Quick Group behavior. When multiple tracks are selected, these actions will solo, mute, or arm all selected tracks at once. Additionally, if you have tracks selected and trigger one of these actions on a *non-selected* channel, the selected tracks will follow the state of the one you triggered from, just like Reaper.

You can set these new actions as your primary Solo/Mute/Arm behaviors, or assign them to modifiers as needed. This makes it easy to match Fader and Pan grouping as well. 

Example (Tracks variants as default):
```
Zone Track

    RecordArm|               TracksRecordArm
    Shift+RecordArm|         TrackRecordArm                      // Unique RecordArm

    Solo|                    TracksSolo                           
    Shift+Solo|              TrackSolo                           // Unique Solo


    Mute|                    TracksMute
    Shift+Mute|              TrackMute                           // Unique Mute
```

Or, you can maintain the existing behavior and assign the Tracks variants to a modifier:
```
Zone Track

    RecordArm|               TrackRecordArm                      // Unique RecordArm
    Shift+RecordArm|         TracksRecordArm

    Solo|                    TrackSolo                           // Unique Solo
    Shift+Solo|              TracksSolo


    Mute|                    TrackMute                           // Unique Mute
    Shift+Mute|              TracksMute
```

Contributor: Funkybot

---

## New: iCON Display Feedback Processors with Color Support

CSI now includes full support for the iCON V1M control surface, which features color displays and two sets of display rows (Upper and Lower). The new `IConDisplay` feedback processor handles color updates and text display for all segments of both display rows.

To set up the iCON displays in your `Surface.txt`

```
Widget Display1Upper1
    FB_IconDisplay1Upper 0
WidgetEnd

Widget Display1Upper2
    FB_IconDisplay1Upper 1
WidgetEnd

Widget Display1Upper3
    FB_IconDisplay1Upper 2
WidgetEnd

Widget Display1Upper4
    FB_IconDisplay1Upper 3
WidgetEnd

Widget Display1Upper5
    FB_IconDisplay1Upper 4
WidgetEnd

Widget Display1Upper6
    FB_IconDisplay1Upper 5
WidgetEnd

Widget Display1Upper7
    FB_IconDisplay1Upper 6
WidgetEnd

Widget Display1Upper8
    FB_IconDisplay1Upper 7
WidgetEnd

Widget Display1Lower1
    FB_IconDisplay1Lower 0
WidgetEnd

Widget Display1Lower2
    FB_IconDisplay1Lower 1
WidgetEnd

Widget Display1Lower3
    FB_IconDisplay1Lower 2
WidgetEnd

Widget Display1Lower4
    FB_IconDisplay1Lower 3
WidgetEnd

Widget Display1Lower5
    FB_IconDisplay1Lower 4
WidgetEnd

Widget Display1Lower6
    FB_IconDisplay1Lower 5
WidgetEnd

Widget Display1Lower7
    FB_IconDisplay1Lower 6
WidgetEnd

Widget Display1Lower8
    FB_IconDisplay1Lower 7
WidgetEnd

Widget Display2Upper1
    FB_IconDisplay2Upper 0
WidgetEnd

Widget Display2Upper2
    FB_IconDisplay2Upper 1
WidgetEnd

Widget Display2Upper3
    FB_IconDisplay2Upper 2
WidgetEnd

Widget Display2Upper4
    FB_IconDisplay2Upper 3
WidgetEnd

Widget Display2Upper5
    FB_IconDisplay2Upper 4
WidgetEnd

Widget Display2Upper6
    FB_IconDisplay2Upper 5
WidgetEnd

Widget Display2Upper7
    FB_IconDisplay2Upper 6
WidgetEnd

Widget Display2Upper8
    FB_IconDisplay2Upper 7
WidgetEnd

Widget Display2Lower1
    FB_IconDisplay2Lower 0
WidgetEnd

Widget Display2Lower2
    FB_IconDisplay2Lower 1
WidgetEnd

Widget Display2Lower3
    FB_IconDisplay2Lower 2
WidgetEnd

Widget Display2Lower4
    FB_IconDisplay2Lower 3
WidgetEnd

Widget Display2Lower5
    FB_IconDisplay2Lower 4
WidgetEnd

Widget Display2Lower6
    FB_IconDisplay2Lower 5
WidgetEnd

Widget Display2Lower7
    FB_IconDisplay2Lower 6
WidgetEnd

Widget Display2Lower8
    FB_IconDisplay2Lower 7
WidgetEnd
```

```
Zone Track

    DisplayUpper|            TrackNameDisplay { Track }
```

Contributor: jrauber.av.

---

## Improved: Auto Track Coloring for XTouch, iCON, Asparion Surfaces

Previously, CSI only updated track colors for the XTouch, Asparion, and iCON surfaces when a zone was rebuilt, meaning color changes weren’t reflected in real-time. With this update, track colors are updated instantly as they change—no need to reload or change zones. 

Contributor: Geoff.

---