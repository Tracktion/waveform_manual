# Built-in Extensions <span class="pro">PRO</span> { #built-in-extensions }

> 📝 **Edition:** Waveform Pro.

Waveform Pro comes with eleven extensions already installed: tools with their own controls that sit in the Browser, in the extension panel or in Waveform's menus. This chapter describes each one, in alphabetical order. [Extensions](extensions.md) explains how extensions work in general, how to install more and how to manage them.

![](images/built-in-extensions-menu@2x.png)

*The Extensions menu, with a section for each running extension*

## Finding the Built-in Extensions

Each extension appears in one or more of these places:

- **The Browser**: every extension with a side panel shares the **Extensions** tab. Pick the one to show from the selector at the top of the tab.
- **The extension panel**: a panel that docks under the tracks, for extensions that need more room. Its header has the same kind of selector, a button to float the panel in its own window (or dock it again) and a close button. Show or hide it from the eye button with **Show/Hide the extension panel**.
- **The main menu**: the **Extensions** menu has a section for each running extension, with **Show *name* Panel** and **Show *name* in Side Panel** items and any commands the extension adds. It also has **Float Extension Panel**, **Install Extension...** and **Manage Extensions...**, which opens *Settings > Extensions*.
- **The Actions panel and right-click menus**: an extension can add an action for a particular kind of selection. In right-click menus these items sit under an **Extensions** heading.

An extension with both a side panel and a detail panel shows in one of them at a time: whichever you opened last.

| Extension | Browser | Extension panel | Menus and actions |
|---|---|---|---|
| Arpeggiator | Yes | Yes | |
| Channel Strip | Yes | | |
| Chord Pad | Yes | Yes | |
| Loudness | Yes | Yes | |
| MIDI Tools | Yes | | **Humanise** in the Actions panel and right-click menu for MIDI clips and notes |
| Mix Stage | Yes | Yes | |
| Mixer Lite | | Yes | |
| Reference A/B | Yes | | **Switch Mix/Reference** in the Extensions menu |
| Score | Yes | Yes | |
| Session Notes | Yes | Yes | |
| Stem Export | Yes | | **Export Stems** in the Extensions menu |

Every action an extension takes on your Edit is one undo step, so **Cmd + Z / Ctrl + Z** puts it back.

> 📝 **Note:** A built-in extension can't be edited or removed, but you can switch it off in *Settings > Extensions*. To change how one works, ask the AI Assistant to make a copy of it under a new name and change the copy. See [Extensions](extensions.md).

## Arpeggiator

Arpeggiator turns the chords in a MIDI clip into arpeggios or strums. It shows a before-and-after preview, lets you hear the result on the clip's track before you commit to it, and can play held chords live, from the preview or a MIDI keyboard, so you can record them.

It works on the selected MIDI clip. If notes are selected in the MIDI editor, only those change; otherwise the whole clip does. The line above the preview names the clip and says which.

![](images/built-in-extensions-arpeggiator@2x.png)

*Arpeggiator in Arpeggiate mode, with the original chords outlined and the arpeggio filled in*

### The Preview

The preview draws the first few bars of the clip: the original notes as outlines (**Before**) and the result as solid notes (**After**), brighter for louder notes. The count beside the key says how many chords became how many notes.

Click and hold a chord in the preview to hear it played with the current settings, for as long as you hold it. With the preview focused, **Left** and **Right** pick a chord and holding **Space** or **Return** plays it.

### Arpeggiate Settings

Choose **Arpeggiate** at the top to use these.

**Pattern** (Choices: Up, Down, Up and down, Down and up, Random): The order the notes of each chord play in. (Default: Up)

**Rate** (Choices: 1/4, 1/8, 1/8T, 1/16, 1/16T, 1/32): How fast the notes play. T is a triplet. (Default: 1/16)

**Octaves**: How many octaves the pattern climbs through, from 1 to 4. (Default: 1)

**Gate**: Each note's length as a percentage of a step, from 10% to 100%. Lower values give a staccato pattern. (Default: 80%)

**Swing**: Pushes every second step later, from 0% to 75%. (Default: 0%)

**Accent**: Makes notes on the beat louder, and the others slightly softer, by up to 40 velocity steps. (Default: +12)

**Only chords**: Leaves single notes, such as a melody line, as they are. (Default: on)

### Strum Settings

Choose **Strum** at the top to spread each chord's notes out like a guitar strum instead.

**Direction** (Choices: Low to high, High to low, Alternate): Which note comes first. **Alternate** goes down then up, like strumming down and up. (Default: Low to high)

**Spread**: The time from the first note to the last, from 0 to 250 ms. (Default: 60 ms)

**Taper**: Makes each later note a little softer, from 0% to 20% per note. (Default: 6%)

**Humanise**: Adds small random changes to the timing, from 0% to 100%. (Default: 20%)

**End notes together**: Shortens the later notes so every note of the chord still ends at the same time. (Default: on)

### Auditioning and Applying

The dice button (**New random choices**) appears when the result has something random in it (the **Random** pattern, or a strum with **Humanise** above 0). Click it for a new set of random choices.

To try the result and then write it:

1. Select a MIDI clip with chords in it.
2. Stop playback, then click **Audition**. The result loops over the bars in the preview, on the clip's track, without changing the clip. Change the settings while it plays and you hear the change straight away.
3. Click **Stop** when you have heard enough.
4. Click **Apply** to write the result into the clip.

After applying, you can change the settings and click **Apply** again: Arpeggiator starts again from the original notes rather than arpeggiating its own result.

### Playing and Recording Held Chords

Holding a chord in the preview plays it on the clip's track. To record what you play, arm a MIDI input on that track and start recording, then hold chords in the preview. The status line under the buttons says whether you are recording.

To play from a MIDI keyboard instead:

1. Click **MIDI** under the preview.
2. Select the track to play: the selected track, the selected clip's track or the track of the selected plugin. No clip is needed.
3. Play a chord on the track's MIDI keyboard. The keys you hold are the chord, arpeggiated or strummed with the current settings for as long as you hold them.

While the song is playing, arpeggios step in time with it. When it's stopped, they start as soon as you play. If the track has no MIDI input, a message under the **MIDI** button says so.

## Channel Strip

Channel Strip shows the controls for one track in the Browser: level, pan, mute and solo, record arm, polarity, automation mode, its plugins and its sends. It follows the track you select, so you can keep it open while you work in the arrangement. In a thin Browser the controls are stacked in one column, with the plugins at the top and the fader at the bottom.

![](images/built-in-extensions-channel-strip@2x.png)

*Channel Strip showing a vocal track with its picture, plugins and a reverb send*

### Track Controls

**Track menu**: The button at the top shows the track's name and output. Click it to choose another track from a list; choosing one selects it in Waveform.

**Pan**: Drag up or down to pan. Double-click to centre.

**M** and **S**: Mute and solo. **S** shows **SI** when the track is solo isolated.

**Record arm**: Arms the track's first input to record. If the track has no input, the tooltip says to assign one.

**Invert Polarity** (Ø): Flips the track's polarity.

**Automation mode** (Choices: Read, Touch, Latch, Write): Click to choose the track's automation mode. The button takes the mode's colour.

**Level**: The fader. Drag to change the level, hold **Shift** for fine moves, and double-click for 0 dB. The readout under it shows the fader level.

The meters show the track's output, with a clip light at the top. The peak readout beside the fader level holds the loudest peak; click it, or the clip light, to reset both. With the fader or pan knob focused, the arrow keys move it, **Shift** makes the steps finer, **Page Up** and **Page Down** make them larger, and **Home** and **End** go to the ends.

If the track has a picture, it appears between the two halves of the strip.

### Plugins

The **Plug-ins** list shows the track's plugins in order, with a count of how many are switched on. The track's Volume & Pan, meter and aux send plugins are left out of the list.

- Click the dot on a row to switch the plugin on or off.
- Click its name to select it in Waveform.
- Click the window button on the right to open the plugin's window.
- Drag a row by its grip to move the plugin to a new place in the chain. With a name focused, **Alt + Up** or **Alt + Down** moves it one place.
- Click **×** on a row to remove the plugin from the track, or press **Delete** or **Backspace** with its name focused. **Undo** brings it back.
- Click **Add plug-in** to choose a plugin to add to the track.

### Sends

When the track sends to any aux buses, the **Sends** section lists each bus with a level slider from -60 to +6 dB.

## Chord Pad

Chord Pad gives you a pad for every chord in a key. Hold a pad to hear the chord on the selected track, write chords at the cursor to sketch a progression, or play the pads from a MIDI keyboard. Pads can be recorded like any MIDI input, and each one can have its own voicing.

![](images/built-in-extensions-chord-pad@2x.png)

*Chord Pad in C minor, with a pad held and the suggested next chords highlighted*

### The Pads

**Key**: The root note and scale (Major, Minor, Dorian, Phrygian, Lydian, Mixolydian, Harmonic Minor). **Song key** sets both from the key set in the Edit at the cursor.

The pads are in three rows:

- **Diatonic**: the seven chords of the key, each showing its Roman numeral, name and notes.
- **Borrowed**: common chords from outside the key. In a major key these are iv, ♭III, ♭VI and ♭VII from the parallel minor, plus V/V. In a minor key they are IV, V, ♭II and I.
- **Memory**: eight slots for chords of your own.

The colour of each pad shows its function: **Tonic**, **Subdominant**, **Dominant** or **Borrowed**, as the legend under the pads shows.

When **Suggest the next chord** is on, the pads that commonly follow the chord you last played are highlighted.

### Play and Write Modes

**Mode** (Choices: Play, Write): In **Play**, a pad sounds while you hold it, and keys **1** to **7** on your computer keyboard play the diatonic pads. **Shift**-click a pad to write it instead. In **Write**, clicking a pad writes the chord at the cursor. (Default: Play)

**Track**: The button under the mode shows the track the pads play on, its instrument, and the cursor position in bars and beats. The pads follow the track you select in Waveform, the selected clip's track or the track of the plugin you opened. Click the button to pick another track from a list.

A written chord goes into the selected MIDI clip when the cursor is inside it, replacing whatever was there for the chord's length. Otherwise it goes into a new clip on the track. You hear the chord briefly as it is written.

### Chord Settings

The settings card applies to every pad, or to one pad of your choice:

**Settings for** (Choices: All pads, This pad): **All pads** sets the settings for every pad that has none of its own. **This pad** sets them for the pad you played last only, and its name shows beside the switch. **Reset** makes that pad use the settings for all pads again.

**Chord** (Choices: Triad, 6th, 7th, 9th, add9, sus2, sus4): How many notes each chord has and which. (Default: Triad)

**Inversion** (Choices: Smooth, Root, 1st, 2nd, 3rd): Which note of the chord is lowest. **Smooth** picks the inversion closest to the last chord, so a progression moves as little as possible. **3rd** is for chords of four notes or more. (Default: Smooth)

**Voicing** (Choices: Close, Drop 2, Drop 3, Open): **Close** keeps the notes as close together as they go. **Drop 2** and **Drop 3** move the second or third note from the top down an octave. **Open** raises every other note an octave for a wide sound. (Default: Close)

**Velocity**: How hard the chord is played, from 1 to 127. (Default: 96)

**Strum** (Choices: Off, Up, Down): Plays the notes one after another, lowest first (**Up**) or highest first (**Down**). The slider beside it sets the time between notes, from 5 to 80 ms. (Default: Off, 25 ms)

**Humanise**: Nudges each note's timing and velocity a little, from 0% to 100%, so the chord sounds played. (Default: 0%)

**Octave**: Moves the chord down or up an octave. The display shows the C the chord is built from. (Default: C3)

**Add bass note**: Adds the chord's root an octave below. (Default: off)

The second card sets how chords are written:

**Length** (Choices: 1 beat, 2 beats, 1 bar, 2 bars): How long each written chord is. (Default: 1 bar)

**Move playhead on after each chord written**: Moves the cursor to the end of each chord you write, ready for the next. (Default: on)

**Suggest the next chord**: Highlights likely next chords. (Default: on)

The **Progression** row at the bottom shows the last eight chords you played or wrote. Click **Clear** to empty it.

Chord Pad's settings, pad settings and memory slots are kept between sessions and are the same in every Edit.

### Memory Slots

To keep a chord in a memory slot:

1. Play a chord on a pad, or select notes in the MIDI editor.
2. Click an empty slot (marked **+**). The selected notes are kept if there are any; otherwise the last chord you played is.

Double-click a slot to rename it, or press **F2** with it focused. Click its **×**, or press **Delete**, to empty it. A memory slot keeps its exact notes, so the chord, inversion, voicing and octave settings don't apply to it, but velocity, strum and humanise do.

### Recording the Pads

To record the pads into a clip as you play them:

1. Select the track and arm one of its MIDI inputs.
2. Start recording.
3. Hold pads in **Play** mode. The track button shows **Recording through the track's armed input**.

Without an armed input, the track button reminds you to arm one.

### Playing the Pads from a MIDI Keyboard

1. Click **MIDI**.
2. Select the track whose MIDI keyboard you want to use.
3. Use the **−** and **+** buttons to choose the octave of the keyboard that plays the pads. (Default: C1 - B1)

In that octave, the white keys play the seven diatonic pads in order, and the black keys play the borrowed pads. In a minor key, which has four borrowed chords, the last black key is silent. How hard you hit a key sets the velocity, and the pad's own velocity setting makes it louder or softer. In **Write** mode, a key writes its chord instead.

## Loudness

Loudness measures how loud your mix is, the way streaming services measure it, and shows how each service would adjust it. It renders the Edit offline to measure it, so you don't need to play it through.

![](images/built-in-extensions-loudness@2x.png)

*Loudness after measuring a mix, with Spotify as the target*

### Measuring

**What to measure** (Choices: Whole mix, Loop, Selected): **Whole mix** measures the whole Edit through the master. **Loop** measures the loop range only, which must be at least a second long. **Selected** measures only the selected tracks. (Default: Whole mix)

Click **Measure** to render and measure. The result stays until you measure again; if the Edit has changed since, the reading says **Edit changed since**.

### The Results

The large figure is the integrated loudness in LUFS, with a scale showing where it sits against the chosen target (the dashed line). Under it, a coloured line says whether you are on target, louder (and so will be turned down) or quieter, and warns if the true peak is over the target's ceiling.

The tiles show:

| Tile | What it shows |
|---|---|
| **True peak** | The highest peak between samples, in dBTP. Shown as a warning when it is over the target's ceiling. |
| **Short-term max** | The loudest three-second stretch, in LUFS. |
| **Momentary max** | The loudest moment, in LUFS. |
| **Loudness range** | How much the loudness changes through the track, in LU. |
| **PLR** | Peak to loudness ratio. Low values mean the mix is heavily limited. |
| **Clipped samples** | How many samples clipped. Shown as a warning when there are any. |

**Level over time** draws the level through the measured section, with the target and your markers on top. Click anywhere on it to move the cursor there.

### Streaming Targets

The **Streaming targets** list shows each service's target loudness and the gain it would apply to your mix: Spotify, Apple Music, YouTube, Amazon Music, Tidal, Podcast, Broadcast (EBU R128) and Club / CD master. Click one to make it the target the reading is compared with. Services turn loud mixes down, and most won't turn a quiet one up past their peak ceiling, so the gain shown takes that into account.

## MIDI Tools

MIDI Tools is a set of one-click edits for MIDI: humanise, strum, swing, arpeggiate and randomise velocity. Each works on the notes selected in the MIDI editor or, when no notes are selected, every note in the selected MIDI clip. The line at the top of the panel says which notes will change.

![](images/built-in-extensions-midi-tools@2x.png)

*MIDI Tools in the Browser, with an SP-1200 style swing chosen*

Each tool is a heading with its settings and a button. Set the controls, then click the button.

**Humanise**, also in the Actions panel and the right-click menu of a MIDI clip or selected notes, uses the settings in the panel:

- **Timing**: How far each note can move, as a percentage of a 16th note, from 0% to 50%. (Default: 10%)
- **Velocity**: How far each note's velocity can change, from 0 to 40. (Default: 8)

**Strum** spreads each chord's notes out:

- **Spread**: The delay between each note of a chord, from 0 to 0.25 beats. (Default: 0.05 beats)
- **Direction** (Choices: Low to high, High to low). (Default: Low to high)

**Arpeggiate** plays each chord one note at a time, at a rate of **1/8**, **1/16** (the default) or **1/32**, in the order **Up**, **Down**, **Up and down** or **Random**. For more options and a preview, use [Arpeggiator](#arpeggiator).

**Randomise velocity** gives every note a new velocity between **Lowest** (default 60) and **Highest** (default 110). Click **Randomise**.

### Swing

Swing pushes every second note on a grid later, or moves notes by one of Waveform's groove templates.

**Type**: The kind of swing:

- **Swing**: plain swing, at any amount.
- **MPC style**, **Linn LM-1 style**, **SP-1200 style**, **Drumulator style**: swing in the steps each of these drum machines offered. The MPC allows any amount from 50% to 75%; the others have a few fixed steps, which the hint under the heading lists, and the nearest step to **Amount** is used. Choosing one of these sets **Grid** to 1/16.
- Any of your groove templates, as in a MIDI clip's groove menu.

**Grid** (Choices: 1/8, 1/16, 1/8 triplet, 1/16 triplet, and Groove's own for a groove template): Which notes swing: every second one on this grid. A groove template starts on its own grid. (Default: 1/8)

**Amount**: Where the swung note lands between its neighbours, from 50% to 75%. 50% is straight, 66% is a triplet feel and 75% is dotted. Not shown for groove templates. (Default: 58%)

**Strength**: How much of a groove template to apply, from 0% to 100%. Shown only for templates that have a strength. (Default: 50%)

Swing follows the Edit's bars, so a clip that starts off the beat still swings in time with the song.

## Mix Stage

Mix Stage shows your mix as a 3D stage. Each track is a sphere: left to right by pan, front to back by level (the front is loudest), and higher the brighter it sounds. The more a track sends to a reverb, the hazier its sphere. Drag the spheres to mix.

![](images/built-in-extensions-mix-stage@2x.png)

*Mix Stage with a band spread across the stage, and the vocal and guitar hazy from their reverb send*

### Moving Tracks

- Drag a sphere across the floor to change its pan and level together.
- Drag a sphere up or down to tilt its tone. The first time, Mix Stage adds a 4-Band Equaliser of its own to the track, before any sends, and sets its high and low shelves in opposite directions by up to 6 dB. A small tilt snaps back to flat, so it's easy to undo.
- Hold a key while dragging to move along one direction only:

| Direction | Mac | Windows and Linux |
|---|---|---|
| Left and right (pan) | **Shift** | **Shift** |
| Front and back (level) | **Cmd** | **Ctrl** |
| Up and down (tone) | **Opt**, or **Shift + Cmd** | **Alt**, or **Ctrl + Shift** |

- **Shift**-click or **Cmd**-click / **Ctrl**-click spheres to add them to the selection. Dragging then moves every selected sphere together.
- Hover over a sphere, or select one, to see its name, pan, level, brightness and reverb send at the bottom left of the stage.

The legend in the corner shows the keys and colours for each direction. Where names would overlap, they are shown as one name with a count, such as "Drums +3".

### Moving Tracks from the Keyboard

Each track on the stage can take keyboard focus. Click in the stage, then press **Tab** until the track's name shows at the bottom left.

- **Left** and **Right** pan the track, and **Up** and **Down** change its level by 1 dB. Hold **Shift** for finer steps.
- **Return** or **Space** selects the track.

### Looking Around

Drag the empty floor to orbit the stage, and scroll to zoom. The **Back to the front view** button returns to the starting view.

**Place by brightness** renders each track offline and sets its height by how bright it sounds. Until you use it, height shows only the tilt EQ.

### Reverb

Right-click a sphere, or a selection of spheres, to open its reverb menu. A reverb bus is a track with an aux return followed by a reverb plugin.

- Each reverb bus has a send slider from -60 to +6 dB, and an **Edit** button that opens the reverb's window.
- **New reverb bus** adds a track named Reverb with an aux return and Waveform's Reverb (set fully wet), and sends the chosen tracks to it.

The haze on each sphere follows its send level.

## Mixer Lite

Mixer Lite is a compact mixer in the extension panel, with a strip for each track and the master. It is a lighter alternative to Waveform's own Mixer, and was built as a web page, so it is also an example of what a web extension can do.

![](images/built-in-extensions-mixer-lite@2x.png)

*Mixer Lite with folder and submix strips, during playback*

Each strip has the track's name, a pan knob, **M** and **S** buttons, a fader with a level scale, a stereo meter with a clip light, and readouts of the fader level and loudest peak.

- Click a track's name to select it.
- Drag the fader or pan knob up and down. Double-click the fader for 0 dB, or the pan knob to centre it. Hold **Shift** for fine moves.
- Click the peak readout or clip light to reset them.

Folder and submix tracks have darker strips with a button that shows or hides the tracks inside. Which folders are closed is remembered for each Edit. The master strip is on the right.

## Reference A/B

Reference A/B switches between your mix and a reference track (a finished commercial track you're comparing against), and matches the reference's loudness to your mix so you compare like with like.

![](images/built-in-extensions-reference-ab@2x.png)

*Reference A/B with the mix and reference measured and matched*

**Reference track**: The track your reference is on. Choosing it mutes it.

**Mix** and **Reference**: Click **Mix** to hear your mix with the reference muted, or **Reference** to hear only the reference. *Extensions > Switch Mix/Reference* switches between them. The line under the buttons says what you are hearing.

**Measure loudness**: Renders your mix and the reference offline and shows the integrated loudness of each in LUFS.

**Set the reference's level to match**: After measuring, turns the reference track down or up to the mix's loudness. The reference track needs a Volume & Pan plugin for this. (Default: on)

**Bypass master plug-ins on the reference**: Switches off your master plugins while you listen to the reference, as a finished master shouldn't go through your limiter and EQ again. They're switched back on when you return to the mix. (Default: on)

To compare your mix with a reference:

1. Import the reference into a track of its own.
2. Choose that track as the **Reference track**.
3. Click **Measure loudness**.
4. Switch between **Mix** and **Reference** while the song plays.

## Score

Score shows a MIDI clip as sheet music that follows playback, and lets you write and edit its notes on the staff. It can show a drum staff, dynamics and chord symbols, and export the score as MusicXML or a PDF.

Score shows the selected MIDI clip. Click **Lock** (it changes to **Locked**) to keep showing that clip whatever you select; each Edit keeps its own locked clip. Score reads the notes as written music, tidying their timing for display, but the notes keep their own timing: only the notes you edit change.

![](images/built-in-extensions-score@2x.png)

*Score showing a melody on the grand staff, with dynamics, chord symbols and the notes at the cursor lit*

### Viewing

**Staff** (Choices: Auto, Treble, Bass, Grand, Drums): Which staves the clip is written on. **Auto** chooses from the clip's range of notes. **Drums** puts each General MIDI drum on its own line, with cross noteheads for hi-hats and cymbals, hands above and feet below; choose it yourself for a drum clip. (Default: Auto)

**Display** (Choices: 1/8, 1/16, 1/32): The shortest note value shown. (Default: 1/16)

**Follow**: Scrolls the score to follow playback.

**Wrap**: Wraps the score onto lines that fit the panel's width, instead of one long line.

**Zoom out** (**−**) and **Zoom in** (**+**): Change the size. **Cmd / Ctrl** with the scroll wheel also zooms.

While the song plays, the notes sounding at the cursor are lit. Score follows time signature changes inside the clip, and divides uneven metres the usual way (3+2 in 5/4, 2+2+3 in 7/8). The status bar shows the bar and beat at the cursor, the selection and the key.

### Score Settings

Click the settings button (the sliders icon) for settings that change how this clip is written, not how it plays. They're kept for each clip.

**Key signature**: The project's key at the cursor, or any major or minor key. (Default: The project's key)

**Written for** (Choices: Concert pitch, An octave higher, An octave lower, B flat instrument, E flat instrument, F instrument, B flat tenor): Writes the part transposed for that instrument. (Default: Concert pitch)

**Grand staff split**: The note where the grand staff divides between treble and bass. (Default: middle C)

**Voices on a staff** (Choices: One, Up to two): Whether a staff can show two independent lines. (Default: Up to two)

**Find triplets**: Writes notes that fall on a triplet grid as triplets. (Default: on)

**Fill short gaps**: Writes notes played slightly short as full length, so the score isn't full of small rests. (Default: on)

**Write syncopation without ties**: Writes syncopated rhythms as single notes where readers expect them, rather than tied notes. (Default: on)

**Show dynamics, from velocity**: Writes dynamic marks (ppp to fff) from the notes' velocities, at the first note and wherever the level changes. (Default: on)

**Show chord symbols**: Names the chord sounding in each beat above the staff. (Default: off)

### Editing Notes

The toolbar has these tools. The keys in brackets work when the score has the keyboard focus (click it first).

| Control | Key | What it does |
|---|---|---|
| **Select** | 1 | Click a note to select it (you hear it), **Shift**-click to add to the selection, drag across empty space to select several. Drag notes to move them. Clicking empty space moves the cursor there. |
| **Pencil** | 2 | Click to write a note of the chosen value; drag to place it. On the drum staff, the line you click picks the drum. |
| **Eraser** | | Click or drag over notes to delete them. |
| **Step** | N | Turns step input on and off. See below. |
| Note values | 3-8 | Whole, half, quarter, eighth, sixteenth and thirty-second note. With **Select**, sets the selected notes to that value. |
| **Dotted** | . | Makes the value dotted. |
| **Triplet** | 9 | Writes triplets. With notes selected, squeezes them into a triplet. |
| **Rest** | 0 | Writes silence, clearing what's there. |
| **Tie** | T | Ties the selected note to the next one, or lengthens it. |
| Flat, sharp | -, + | Lowers or raises the selected notes a semitone. |
| Respell | J | Writes the selected notes with their other name, such as A sharp for B flat. |
| **Dynamic** | | Sets the selected notes' velocity to a dynamic, from ppp to fff. |

Other keys:

- **Up** and **Down** move the selected notes a semitone, or an octave with **Shift**.
- **Left** and **Right** select the previous or next note.
- **Alt + Left** and **Alt + Right** nudge the selected notes by the **Display** value.
- **Delete** or **Backspace** deletes the selected notes.
- **Cmd + A / Ctrl + A**, **Cmd + C / Ctrl + C**, **Cmd + X / Ctrl + X** and **Cmd + V / Ctrl + V** select all, copy, cut and paste.
- **Esc** clears the selection.

Other keys, such as **Space** to play and undo, go to Waveform as usual. After **Space**, click the score again before typing more notes. Each edit is one undo step.

### Step Input

Step input writes notes at the cursor from the computer keyboard:

1. Click in the score where you want to start, then press **N** (or click **Step**).
2. Press **3** to **8** for the note value, and **.** for dotted.
3. Press **A** to **G** to write a note. Hold **Shift** to add the note to the chord you just wrote.
4. Press **0** for a rest, **Left** and **Right** to move the cursor, and **Backspace** to step back.
5. Press **Esc** to finish.

Step input writes pitches, so it isn't used on the drum staff: use the pencil there. It stops at the end of the clip, so make the clip longer to carry on.

### Exporting

Click **Export** and choose:

- **MusicXML...**: for notation programs such as MuseScore, Dorico and Sibelius. The file holds the score as shown, with its ties, triplets, voices, dynamics and chord symbols.
- **PDF...**: A4 pages to print or share. The pages are pictures rather than editable text, so a very long score makes a large file.

You choose where each file is saved.

## Session Notes

Session Notes keeps notes and a to-do list with each Edit. Pin a to-do to the cursor position to jump back to that spot later.

![](images/built-in-extensions-session-notes@2x.png)

*Session Notes with mix notes and a to-do list, some items pinned to bars*

The header shows the Edit's name and **Saved** once your changes are kept.

**Notes**: Free text for ideas, lyrics, mix notes or anything else.

**To do**: Type in **Add a to-do** and press **Return** to add an item. The count and bar show how many are done.

- Click the tick box to mark an item done or not done. Done items move to a **Done** list, which you can open and close.
- Click an item's text to edit it. Clearing the text deletes it.
- Click **×** to delete an item.

To pin to-dos to a position:

1. Move the cursor to the spot.
2. Click **Playhead** beside the to-do field so it's highlighted.
3. Add the to-do. It shows the bar and beat.

Click the position on a pinned item to move the cursor back there.

> 📝 **Note:** The notes are saved in the Edit, so they go with it when you archive the project, share it or open it on another computer.

## Stem Export

Stem Export renders each track to its own file in one go, all the same length so they line up when imported, ready to send to a mix engineer or remixer.

![](images/built-in-extensions-stem-export@2x.png)

*Stem Export with six of eight tracks included*

**Tracks**: Click a track's dot to include it or leave it out. **All** and **None** include or leave out every track. At first, tracks with no clips are left out.

**Format** (Choices: WAV, AIFF, FLAC) and bit depth (Choices: 16-bit, 24-bit, 32-bit float). (Default: WAV, 24-bit)

**Range** (Choices: Whole edit, Loop range): How much of the Edit each stem covers. (Default: Whole edit)

**File names** (Choices: Track name, 01 Track name, Edit - Track name). (Default: Track name)

**Let reverb and delay tails ring out**: Carries on rendering past the end so tails aren't cut off. (Default: on)

**Process through the master plug-ins**: Usually left off, as stems are mixed again elsewhere. (Default: off)

**Keep sidechains working**: Also renders, silently, the tracks that feed sidechains and sends, so each stem sounds as it does in the mix. (Default: on)

**Destination**: Stems go into a Stems folder beside the Edit's file. Click **Change...** to choose another folder, and **Show in folder** to open it.

To export stems:

1. Save the Edit, or click **Change...** and choose a folder.
2. Include the tracks you want.
3. Set the format and options.
4. Click **Export** (the button shows how many stems). The line under it says how many were exported, and names any track skipped for having no audio.

*Extensions > Export Stems* exports with the current settings without opening the panel.

## ⚡ Things to Watch Out For

- **Keys 1 to 7 belong to Chord Pad while it has the keyboard focus.** They play pads, so Waveform's own shortcuts on those keys don't work until you click elsewhere.
- **Auditioning needs the transport stopped.** Arpeggiator's **Audition** plays on the clip's track, so the clip itself would be heard too while the song plays.
- **Stem Export's folder choice doesn't last.** A folder outside the project that you chose in an earlier session has to be chosen again before Stem Export can write to it; it asks when it needs to.
- **Extension data is saved in the Edit but isn't undone.** Session Notes, Score's per-clip settings, Mix Stage's record of its EQs and what Reference A/B, Stem Export, Loudness and Mixer Lite remember about an Edit go with the Edit, but **Undo** doesn't change them. Save the Edit to keep them. Chord Pad's settings and Score's zoom are kept on this computer and are the same in every Edit.

## Moving On

[Extensions](extensions.md) covers installing, approving and managing extensions, and asking the AI Assistant to make your own.
