# Screen Readers and Keyboard Access

Waveform works with screen readers such as VoiceOver on macOS and NVDA on Windows. With screen reader support on, you can move around an Edit, play and record, mix, edit MIDI and automation, and add plugins from the keyboard, and Waveform tells your screen reader what changed.

## Turning On Screen Reader Support

Screen reader support turns itself on while VoiceOver, NVDA, JAWS or Narrator is running, so there is nothing to set up. If your screen reader is already running when Waveform opens, support is on from the start; if you start or stop it later, Waveform follows.

To turn it on or off yourself from anywhere in Waveform, press **Cmd + Option + F6 / Ctrl + Alt + F6**, or choose `View > Screen reader support`. Waveform says "Screen reader support on" or "off", and keeps your choice instead of following the screen reader. To make it follow again, set it back to **Automatic** in `Settings > General`, under **Accessibility**.

**Screen reader support** (Choices: Automatic, On, Off): Lets screen readers read the tracks and clips in an Edit, draws a focus outline around the control that has keyboard focus, and has Waveform announce selections, transport changes and edits. **Automatic** turns it on only while a screen reader is running. (Default: Automatic)

Most of the app's controls, such as buttons, sliders, menus and the Settings pages, are named for screen readers whether or not this setting is on. The setting adds the Edit itself: tracks, clips, notes and automation points.

> 📝 **Note:** A screen reader asks the app about everything on screen many times a second, so with the setting on, Waveform uses more CPU while a screen reader is running. With no screen reader running, the difference is small. If you don't use a screen reader, leave it on **Automatic**, which keeps it off.

## Moving Between Areas

The Edit tab is split into areas: the side panel you have open in the Browser (for example the Assistant, Files or Session Notes), Tracks, the Content editor (the Detail Editor), Mixer, Actions and Transport.

- **F6** moves keyboard focus to the next area and says its name. **Shift + F6** moves to the previous one.
- Inside an area, **Tab** and **Shift + Tab** move from control to control.
- **Return** or **Space** presses the focused control, and the arrow keys change a focused value such as a slider or a number.

> 💡 **Tip:** F6 used to be the shortcut for **Fit tracks vertically**. That command is now on **Option + Z / Alt + Z** in the default key mappings. The Legacy and Alternative key mapping presets keep it on F6.

## Tracks and Clips

In the Tracks area, each track reads its name and state, for example "Track 1, muted, 20 clips", and each clip reads its type, name and position, for example "MIDI Clip, Clip 2.1, from bar 1, beat 1 to bar 3, beat 1".

- **Option + Up / Alt + Up** and **Option + Down / Alt + Down** select the track above or below.
- **Option + Right / Alt + Right** moves from a track into its first clip, and then from clip to clip. **Option + Left / Alt + Left** moves back, and from the first clip back out to the track.
- Keyboard focus follows the selection, so your screen reader reads each track or clip in full as you move.

Each track's Mute and Solo are separate checkboxes, and its volume and pan are sliders that read their values. The Tracks side panel lists every track's clips as a tree, so you can also find a clip there; moving onto a clip selects it.

## Hearing Where You Are

These commands say something about the Edit without moving the selection.

| Command | Mac | Windows / Linux |
|---|---|---|
| Speak the cursor position | Shift + Option + C | Shift + Alt + C |
| Speak what is selected | Shift + Option + S | Shift + Alt + S |
| Speak the loop range | Shift + Option + L | Shift + Alt + L |
| Speak the tempo, time signature and key at the cursor | Shift + Option + T | Shift + Alt + T |

Waveform also announces when playback or recording starts, where the transport stopped (for example "Stopped at bar 2, beat 2.25"), when Loop, Click or Punch is turned on or off, and what an Undo or Redo changed.

## MIDI Editing

- **Piano roll**: after a key command that changes the selection or moves notes (select next or previous note, Option + arrow keys, nudges, octave moves, step entry), Waveform says which notes are selected: a single note in full, or for several, for example "3 notes, C3 to G3, from bar 1, beat 1".
- **MIDI Event List**: each row reads the whole event, for example "Note E3 (52), velocity 100, at bar 1, beat 1, length 1 beat". The arrow keys move through the events and select them. **Return** edits the selected event: **Tab** steps through its fields, the arrow keys change a value, and **Escape** returns to the list. See [The MIDI Event List](midi-editing.md#the-midi-event-list).
- **Step clips**: the step sequencer pattern takes keyboard focus. The arrow keys move between cells, **Space** turns the focused cell on or off, and each cell reads its row, step and state, for example "Bass Drum 1, step 3 of 16, on".

## Automation

Select an automation lane and press **Option + Right / Alt + Right** to step into its points. **Option + Left / Alt + Left** and **Option + Right / Alt + Right** then move from point to point, and each point reads its parameter, number, value and time, for example "Volume, point 2 of 3, +1.54 dB, at bar 2, beat 1".

The **Add automation point at cursor** command adds a point at the transport cursor on the selected lane. It has no default shortcut; assign one in `Settings > Keyboard Shortcuts`.

## The Mixer

With focus in the Mixer, **Option + Up / Alt + Up** and **Option + Down / Alt + Down** move from strip to strip. Each strip's controls are named, and its meters read their peak level when your screen reader asks for it.

## Plugins

In the plugin selector, each plugin is a button named after the plugin. Press it to insert the plugin on the selected track, and Waveform says, for example, "Reverb added to Track 1".

Most third-party plugins draw their own windows, which screen readers often can't read. With screen reader support on, plugin windows open on a **Parameter List** instead: one named control per parameter that takes keyboard focus and reads its value with its units, for example "Feedback, 50 %". The view button at the top of the plugin window switches between **Plugin Editor**, **Parameter List** and **Faceplate**.

## The AI Assistant and Extensions

The [AI Assistant](ai-assistant.md) and extensions with their own pages work with screen readers: their controls are named, and the Assistant reads each finished reply once.

Two of the [built-in extensions](built-in-extensions.md) that draw pictures also describe them:

- **Score**: The score reads its clip, track and length, and the cursor, selection and notes you write are announced as you work with its keys. See [Editing Notes](built-in-extensions.md#editing-notes).
- **Mix Stage**: Each track on the stage is a button that reads its name, pan and level. The arrow keys move it, and the new pan or level is read out. See [Moving Tracks from the Keyboard](built-in-extensions.md#moving-tracks-from-the-keyboard).

The **Ask the Assistant** command opens the Assistant with keyboard focus in its message box. It has no default shortcut; assign one in `Settings > Keyboard Shortcuts`.

## Changing the Shortcuts

Every command in this chapter can be reassigned in `Settings > Keyboard Shortcuts`. Search for the command's name, then add or change its key. See [Keyboard Shortcuts](keyboard-shortcuts.md).

## ⚡ Things to Watch Out For

- The default shortcuts don't use VoiceOver's **Control + Option** keys or NVDA's **Insert** and **Caps Lock** keys, so they don't clash with your screen reader's own commands.
- Graph displays, such as EQ curves and compressor graphs, and the windows of some built-in synthesisers and samplers, are only partly readable. Use the Parameters page in the Plugins tab of the Detail Editor to reach their parameters.
- On Windows, moving keyboard focus into the Assistant and extension pages with F6 isn't finished yet. Click in the page, or use your screen reader's own navigation, to reach it.

## Moving On

[Keyboard Shortcuts](keyboard-shortcuts.md) lists the rest of Waveform's commands, and [Reference: Settings](reference-settings.md) describes every setting.
