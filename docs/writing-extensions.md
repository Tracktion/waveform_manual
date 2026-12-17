# Writing Extensions <span class="pro">PRO</span> { #writing-extensions }

> 📝 **Edition:** Waveform Pro.

This chapter is for anyone who wants to make an extension by hand. You need to know a little JavaScript. If you'd rather describe what you want and have it built for you, ask [the AI Assistant](ai-assistant.md). For installing and using extensions, see [Extensions](extensions.md).

> 📝 **Note:** Extensions are in beta, but what's described here is meant to last: an extension you write now should keep working in later versions. Anything that isn't documented, or whose name starts with an underscore, may change.

## What's in an Extension

An extension is a folder holding these files:

| File | What it's for |
|---|---|
| `manifest.json` | The extension's name, permissions and where it appears. Required. |
| `main.js` | The script that does the work. Required. |
| `ui.json` | The controls of a native extension. |
| `web/index.html` | The page of a web extension, with any other files it uses beside it. |
| `lang/German.json` | Translations, one file per language. Optional. |
| `preview.png` | A picture for sharing. Waveform makes one when you export if there isn't one. |

## A First Extension

This one adds a slider and a button to the Browser that make the notes in a MIDI clip louder or quieter.

![](images/writing-extensions-velocity-nudge@2x.png)

*The finished extension in the Browser*

1. In *Settings > Extensions*, click **Show Extensions Folder**.
2. Make a folder there called `com.example.velocity-nudge`, and put the three files below in it.
3. Click **Reload Extensions**. Velocity Nudge appears at the end of the list, switched off.
4. Switch on **Enabled (Velocity Nudge)** and click **Allow**.
5. Open an Edit, go to the Browser's **Extensions** tab and choose **Velocity Nudge**.

`manifest.json`:

```json
{
  "schema": 1,
  "id": "com.example.velocity-nudge",
  "name": "Velocity Nudge",
  "version": "1.0.0",
  "author": "Your Name",
  "description": "Makes the notes in the selected MIDI clip louder or quieter.",
  "permissions": ["edit"],
  "events": ["selectionChanged"],
  "placements": [
    { "type": "sidePanel", "ui": "native" },
    { "type": "contextMenu", "selection": "midiClip", "handler": "nudge", "label": "Nudge Velocity" }
  ]
}
```

`ui.json`:

```json
{
  "type": "column", "gap": 8,
  "children": [
    { "type": "label", "id": "status", "text": "Select a MIDI clip" },
    { "type": "slider", "id": "amount", "label": "Amount", "min": -40, "max": 40, "default": 10, "step": 1 },
    { "type": "button", "label": "Nudge", "onClick": "nudge", "style": "primary" }
  ]
}
```

`main.js`:

```js
function getClip()
{
    return (wf.getSelectedClips ("midi") || [])[0];
}

function nudge()
{
    var clip = getClip();

    if (! clip)
    {
        wf.showMessage ("Select a MIDI clip first");
        return;
    }

    var amount = ext.ui.get ("amount", "value");

    if (amount === undefined || amount === null)
        amount = 10;

    var notes = wf.readMidiNotes (clip).map (function (note)
    {
        var velocity = Math.max (1, Math.min (127, note.velocity + amount));
        return Object.assign ({}, note, { velocity: velocity });
    });

    wf.replaceMidiNotes (clip, notes);
    ext.ui.set ("status", "text", "Changed " + notes.length + " notes");
    ext.log ("Nudged", notes.length, "notes by", amount);
}

ext.on ("selectionChanged", function()
{
    var clip = getClip();
    ext.ui.set ("status", "text", clip ? "Ready: " + wf.getName (clip) : "Select a MIDI clip");
});
```

Select a MIDI clip and click **Nudge**. **Undo** takes the whole change back in one step.

### Changing It

Edit the files in any text editor, then click **Reload Extensions**. Because the files have changed, Waveform asks you to approve the extension again: click **Approve Velocity Nudge...**, then **Allow**.

If something goes wrong, click **Copy Velocity Nudge Log** and paste the text somewhere you can read it. It holds script errors and anything the script wrote with `ext.log`.

The built-in extensions are good examples to learn from. Click **Show [name] Folder** under one, copy its folder and give the copy its own `id`.

## The Manifest

**id**: A lowercase name, unique to the extension, written like a web address backwards. Use a domain you own if you have one. Ids starting with `com.tracktion` or `com.waveform` are refused. Don't change it once people have your extension, as Waveform would treat it as a different one.

**name, author, version, description**: Shown in the install dialog and in Settings. Names and labels can be 60 characters long, and the description 500 characters over 4 lines. The version is numbers separated by dots. Raise it each time you share a new one.

**permissions**: What the extension asks to do. Reading the Edit needs none. Ask for as few as you can, as people see the list before they install.

| Permission | What it allows |
|---|---|
| `edit` | Changing the Edit: tracks, clips, notes, plugins, tempo and levels |
| `transport` | Playback, the cursor, the loop and the clip launcher |
| `ui` | App settings such as the colour scheme |
| `render` | Rendering and analysing audio |
| `files` | Files in the project's folder |
| `files.read`, `files.write` | Reading or writing files anywhere |

Files the user picks with `wf.chooseFile`, `wf.chooseFolder` or `wf.saveTextFile` need no permission, so use those where you can.

**events**: What the extension wants to be told about: `selectionChanged`, `transportChanged`, `editChanged`, `tracksChanged`, `clipsChanged` or `launcherChanged`.

**placements**: Where it appears. List at least one:

| Type | Where | Needs |
|---|---|---|
| `sidePanel` | The Browser's Extensions tab | `"ui"`: `"native"` or `"web"` |
| `detailPanel` | The Extension panel at the bottom of the window | `"ui"`: `"native"` or `"web"` |
| `menu` | The Extensions menu | `"handler"`: the function to run |
| `contextMenu` | Right-click menus | `"handler"`, and `"selection"` for when to show it |
| `actions` | The Actions panel | `"handler"`, and `"selection"` for when to show it |

`"selection"` is one of `any`, `track`, `clip`, `audioClip`, `midiClip`, `midiNote` or `plugin`. The last three types also take a `"label"`.

**minAppVersion**: The oldest Waveform the extension works in. Older ones refuse to install it and say why. Set it to `"14.2.5"` if you use anything marked † below.

## The Script

`main.js` runs once when the extension loads. After that, Waveform calls its functions: the ones named in the manifest and `ui.json`, and the ones you pass to `ext.on`. Declare the named ones with `function` at the top level of the file, or Waveform won't find them.

The script has the same `wf` and `render` objects as a macro. Click **Show API** in the Macro Editor to see everything they can do (see [Macros](macros.md#the-wf-and-render-objects)). Functions that return a list return `null` when no Edit is open, so write `(wf.getTracks ("audio") || [])`.

It also has an `ext` object of its own:

| | |
|---|---|
| `ext.on (event, function)`, `ext.off` | Listens for an event in the manifest. Events carry no details, so read what you need with `wf`. |
| `ext.ui.get (id, property)`, `ext.ui.set (id, property, value)` | Reads or changes a control in `ui.json` |
| `ext.storage.get (key, default)`, `ext.storage.set (key, value)` | Keeps values on this computer between sessions, up to 1 MB |
| `ext.editStorage.get`, `ext.editStorage.set` † | Keeps values in the Edit, up to 256 KB. They aren't part of the undo history. |
| `ext.log (...)` | Writes to the extension's log |
| `ext.has (name)` † | Whether this Waveform has a function, for example `ext.has ("getTrackLevel")` |
| `ext.translate (text, values)` † | The text in Waveform's language |
| `ext.id`, `ext.name`, `ext.version` | From the manifest |
| `ext.appVersion`, `ext.apiLevel`, `ext.language` † | The Waveform version, a number that rises when extensions gain something new, and Waveform's language |

### Limits

Waveform stops an extension that breaks the first two of these, until it's reloaded:

- A call may take a quarter of a second of the script's own time, and 5 seconds in all. Waiting for a dialog, a render or a plugin to load doesn't count.
- No more than 8 dialogs in 10 seconds.
- While `main.js` is loading it can't open a dialog, render or analyse. Do those from a function that the user starts.
- Each event arrives at most 30 times a second. Keep what you do in response short.

## Native Controls

`ui.json` is a tree of `row` and `column` items with controls inside. Controls take their natural size unless you give them a `"size"` in pixels or a `"flex"`, which is a share of the space left over.

| Type | Properties | Its function is given |
|---|---|---|
| `row`, `column` | `children`, `gap`, `padding` | |
| `label` | `text`, `style` (`heading` or `hint`) | |
| `button` | `label`, `onClick`, `style` (`primary` for the main one) | |
| `toggle` | `label`, `default`, `onChange`, `style` (`button` for a light-up button) | true or false |
| `slider`, `knob` | `label`, `min`, `max`, `default`, `step`, `units`, `onChange` | the number |
| `fader` | `onChange` | the level in dB |
| `combo`, `list` | `items`, `onChange`. A list's items can be `{ "text", "enabled" }` to draw an on/off dot, and `onClick` runs when the dot is clicked. | the item's index, from 0 |
| `xyPad` | `label`, `onChange` | `x` and `y`, from 0 to 1 |
| `grid` | `columns`, `rowLabels`, `cells`, `onChange` | `row` and `column` |
| `meter` | `source`: `selectedTrack` or `master` | |
| `separator` | | |

Every control can have an `id`, which the script uses to reach it, a `tooltip`, and an `accent` colour such as `green`, `orange` or `blue`.

## Web Pages

For anything the native controls can't draw, use a web page. This complete extension shows the number of audio tracks in the Extension panel, and keeps it up to date.

![](images/writing-extensions-track-count@2x.png)

*A web extension in the Extension panel*

`manifest.json`:

```json
{
  "schema": 1,
  "id": "com.example.track-count",
  "name": "Track Count",
  "version": "1.0.0",
  "events": ["tracksChanged"],
  "placements": [ { "type": "detailPanel", "ui": "web" } ]
}
```

`main.js`:

```js
// Nothing to do here: the page does the work
```

`web/index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <style>
        body { margin: 16px; font: 14px sans-serif; background: var(--wf-panel); color: var(--wf-text); }
        b { color: var(--wf-accent); }
    </style>
</head>
<body>
    <p>Audio tracks: <b id="count">-</b></p>
    <script>
        async function refresh()
        {
            const tracks = await wf.getTracks ("audio") || [];
            document.getElementById ("count").textContent = tracks.length;
        }

        ext.on ("tracksChanged", refresh);
        refresh();
    </script>
</body>
</html>
```

In a page:

- Calls to `wf` and `render` return promises, so use `await`.
- `ext.call ("name", ...)` runs a function in `main.js` and returns a promise for its result. Use it to reach `ext.storage` and `ext.editStorage`, which pages don't have.
- `ext.beginGesture()` and `ext.endGesture()` go round a drag, so it's undone in one step.
- Use the colour variables, such as `--wf-panel`, `--wf-background`, `--wf-text`, `--wf-dim-text`, `--wf-accent` and `--wf-outline`, and the page follows the user's colour scheme.
- Nothing loads from the internet. Put every script, font and picture the page needs in the `web` folder.
- Keys the page doesn't use go to Waveform as shortcuts. Call `preventDefault()` on the ones it does use.
- Pages are drawn by the computer's own web view, so test on each system you want to support.

Use real buttons, and give anything without visible text an `aria-label`, so that people can use the page from the keyboard and with a screen reader.

## Translating an Extension

Write the extension in English, then add a file for each language in its `lang` folder. Name it as the language appears in Waveform's settings, for example `lang/German.json`:

```json
{
  "Nudge": "Anpassen",
  "Changed {count} notes": "{count} Noten geändert"
}
```

The text in `manifest.json` and `ui.json`, and the text in a page's HTML, is translated for you. For text the script puts together, use `ext.translate ("Changed {count} notes", { count: 12 })`. Anything without a translation stays in English.

## Sharing an Extension

1. Raise the version in `manifest.json`, then reload and approve the extension.
2. In *Settings > Extensions*, click its **Export** button and save the `.wfext` file.
3. Send people the file.

There's no store, and no update check: when you release a new version, people install it over the old one. Tell them what your extension does and why it needs the permissions it asks for, as Waveform tells them to install only from people they trust.
