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

New plural actions—`TracksSolo`, `TracksMute`, and `TracksRecordArm`—are now available to match Reaper’s Quick Group behavior. When multiple tracks are selected and one of these actions is fired on a selected track, it will solo, mute, or arm all selected tracks at once. If multiple tracks are selected and the action gets fired on a non-selected channel, only that channel is affected, mimicking Reaper's Quick Group behavior.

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

CSI now includes full support for the iCON V1M control surface, which features color displays and two sets of display rows (Upper and Lower). The new `FB_iCON_V1MDisplayUpper` and `FB_iCON_V1MDisplayLower` feedback processors handle color updates for the Icon V1M. `FB_iCON_V1XDisplayUpper` and `FB_iCON_V1XDisplayLower` feedback processors exist for use on the iCON V1M Extender.

Contributor: jrauber.av

---

## Improved: Auto Track Coloring for XTouch, iCON, Asparion Surfaces

Previously, CSI only updated track colors for the XTouch, Asparion, and iCON surfaces when a zone was rebuilt, meaning color changes weren’t reflected in real-time. With this update, track colors are updated instantly as they change—no need to reload or change zones. 

Contributor: Geoff.

---