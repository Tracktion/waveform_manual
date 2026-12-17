# Extensions <span class="pro">PRO</span> { #extensions }

> 📝 **Edition:** Waveform Pro.

An extension is a small tool that adds its own controls to Waveform: a chord pad in the Browser, a mixer view at the bottom of the window, a command in a right-click menu. Each one is a script with a place to live in the app, and it works on your Edit the same way you would, so everything it changes can be undone.

Waveform comes with eleven built-in extensions, described in [Built-in Extensions](built-in-extensions.md). You can also install extensions other people have shared, and have the AI Assistant build new ones for you.

> 📝 **Note:** Extensions are in beta. Tracktion doesn't check extensions made by other people, so the dialog you see before installing one is the only check there is. See [Installing an Extension](#installing-an-extension).

## What an Extension Is

An extension is a folder of files: a script that does the work, a description of where it appears, and the list of permissions it needs. Its controls come in one of two kinds:

- A **native** extension is built from Waveform's own controls (knobs, buttons, sliders, meters), so it looks like the rest of the app.
- A **web** extension draws its own page, which allows anything from a score to a 3D view of your mix. Web extensions can't reach the internet.

An extension can put itself in several places at once. Where it appears is up to the extension, so a simple command might only add a right-click menu item, while something like a mixer gets a panel of its own.

The built-in extensions are shown in the language you've chosen for Waveform. Any text that hasn't been translated yet stays in English. An extension made by someone else is translated only if its author included your language.

## Where Extensions Appear

### The Extensions Tab in the Browser

Extensions with a side panel share one **Extensions** tab in the Browser. The tab appears as soon as a running extension has a side panel, beside the built-in tabs such as **Search** and **Assistant**.

At the top of the tab is a selector listing every extension that has a side panel. Choose one to show it. Only the chosen extension's controls are shown, and each Browser remembers its choice with the Edit, so the tab opens on the same extension next time.

![](images/extensions-browser-tab@2x.png)

*The Extensions tab, with its selector at the top showing Chord Pad*

You can also go straight to an extension's side panel from the Extensions menu: choose *Extensions > Show [name] in Side Panel*.

### The Extension Panel

Extensions with a larger view, such as a mixer or a score, can open in the **Extension panel**. It sits along the bottom of the Edit window, below the Mixer if that's showing. Drag its top edge to make it taller or shorter.

![](images/extensions-panel-docked@2x.png)

*The Extension panel docked at the bottom of the window, showing Mixer Lite*

The panel's header holds three controls:

**Extension selector**: Lists every extension that has an Extension panel view. Choose one to switch the panel over to it.

**Float / Dock button**: Moves the panel into its own window, which you can place anywhere (on a second screen, for example). Click it again in the floating window to dock it back at the bottom of the Edit window.

**Close button**: Closes the panel. It's shown only while the panel is docked; close a floating panel with its window's close button.

To open or close the Extension panel:

- Click the eye button at the top right of the Edit window and click the extension icon, **Show/Hide the extension panel**, under the Mixer's row. It opens with the extension the panel showed last in this session, or the first one with a panel. The row is only there when at least one extension has an Extension panel view.
- Choose *Extensions > Show [name] Panel* to open a particular extension. Choose it again to close the panel.
- Choose *Extensions > Float Extension Panel* to float or dock the panel while it's open.

An extension that has both a side panel and an Extension panel view is shown in one of them at a time, whichever you opened last. Opening it in the Extension panel takes it out of the Extensions tab, and choosing it in the Extensions tab closes it in the Extension panel.

![](images/extensions-eye-menu@2x.png)

*The eye button's menu, with the Show/Hide the extension panel row under the Mixer*

### The Extensions Menu

The main menu has an **Extensions** menu. It lists each running extension under its own name, with:

- any commands the extension adds, such as **Switch Mix/Reference** for Reference A/B or **Export Stems** for Stem Export;
- **Show [name] Panel** for an extension with an Extension panel view (ticked while it's showing);
- **Show [name] in Side Panel** for an extension with a side panel.

Underneath are **Float Extension Panel** (while the panel is open), **Install Extension...** and **Manage Extensions...**, which opens *Settings > Extensions*.

![](images/extensions-menu@2x.png)

*The Extensions menu, with each extension's commands and panels under its name*

### Right-click Menus and the Actions Panel

An extension can add items that only appear when the right thing is selected. For example, MIDI Tools adds **Humanise** when you select a MIDI clip or MIDI notes. These items appear:

- at the bottom of the right-click menu, under an **Extensions** heading;
- in the Actions panel, alongside the built-in actions for that selection. See [The Actions Panel](actions-panel.md).

### Keyboard Shortcuts

Every command an extension adds, and every Extension panel, is listed in *Settings > Keyboard Shortcuts* under the **Extensions** category, so you can give it a shortcut like any other command. Commands are named after the extension, for example "MIDI Tools: Humanise", and each Extension panel has a **Show or hide [name]** command.

A shortcut stays assigned while an extension is disabled or stopped. Using it then shows "That extension isn't running" rather than doing nothing. See [Keyboard Shortcuts](keyboard-shortcuts.md) for assigning them.

## Managing Extensions in Settings

*Settings > Extensions* lists every installed extension, built-in ones included. Open it from the **Settings** tab, or choose *Extensions > Manage Extensions...*.

![](images/settings-extensions-page@2x.png)

*Settings > Extensions, with the built-in extensions running*

The three rows at the top apply to all extensions:

**Install from a .wfext file**: Click **Install Extension...** to choose a `.wfext` file and install it. See [Installing an Extension](#installing-an-extension).

**Installed extensions folder**: Click **Show Extensions Folder** to open the folder your installed extensions live in, in Finder or Explorer.

**Reload after editing files**: Click **Reload Extensions** to load every extension again from its files. Use it after you or an agent have changed an extension's files, or to restart an extension that Waveform stopped.

Below them, each extension has a heading with its name and version (built-in extensions are marked "(built-in)"), then a description that includes what the extension asks permission to do and its **Status**:

| Status | What it means |
|---|---|
| Running | The extension is loaded and working. |
| Waiting for you to approve its permissions | It's installed but hasn't been approved, or its files have changed since you approved it. Click its **Approve** button. |
| Disabled | You've switched it off with its **Enabled** switch. |
| Stopped because it took too long to respond, or because it kept opening dialogs | Waveform stopped it. See [When Waveform Stops an Extension](#when-waveform-stops-an-extension). |
| Switched off because Waveform stopped while loading it | Waveform closed unexpectedly while the extension was loading. Switch it on to try again. |
| Not loaded: Waveform was started with Shift held | Your own extensions are left out of this session. Restart Waveform to load them. |
| Needs Waveform [version] or later | It was written for a newer version of Waveform. |
| Not available in this edition | Extensions need Waveform Pro. |
| Not running | It's enabled but not loaded for some other reason. |

Each extension has these controls beside its description. The buttons carry the extension's name, for example **Export Chord Pad...**:

**Enabled**: Switches the extension on or off. A disabled extension disappears from the Browser, menus and panels, but stays installed with its settings. Switching on an extension that hasn't been approved asks for approval straight away.

**Approve...**: Shown only while the extension is waiting for approval. Opens the approval dialog, which lists what the extension asks to do. Click **Allow** to let it run.

**Export...**: Saves the extension as a `.wfext` file to share. See [Exporting and Sharing an Extension](#exporting-and-sharing-an-extension). Not shown for built-in extensions.

**Remove**: Deletes the extension and its folder. Not shown for built-in extensions, which can be disabled but not removed.

**Show [name] Folder**: Opens the extension's own folder, where its files are.

**Copy [name] Log**: Copies the extension's recent messages and errors, to send to its author or paste into a chat with the assistant. Shown only when the extension has logged something.

The page checks the Extensions folder each time you open it, so an extension copied into the folder by hand shows up there, waiting for approval.

## Installing an Extension

Extensions are shared as `.wfext` files. To install one:

1. Double-click the `.wfext` file, or drag it onto the Waveform window. You can also choose *Extensions > Install Extension...* (or click **Install Extension...** in *Settings > Extensions*) and pick the file.
2. Read the **Install extension?** dialog. It shows the extension's name, version, author and id, then the list of things it asks to do. The author's own description comes after that, in quotes.
3. Click **Install** to install it and let it run, or **Cancel** to leave everything as it was.

When it's installed, a message confirms it and the extension appears wherever it places itself: in the Extensions tab, the Extensions menu, or the right-click menus.

If you already have the extension, the dialog is titled **Update extension?** and says which version it replaces, or warns you if the file is older than the version you have. The version you have keeps running until you click **Install**, and if the install fails it's left in place.

![](images/extensions-install-dialog@2x.png)

*The Install extension? dialog, listing what the extension asks to do*

> ⚠️ **Warning:** Extensions run scripts on your computer, and nobody has checked the ones other people share. The name, author and description are whatever the author typed. Only install extensions from people you trust, and read the permission list before you click **Install**.

A file that isn't a valid extension or is too large is refused with a message saying why. So is one whose id starts with `com.tracktion` or `com.waveform`, as those are kept for the extensions that come with Waveform.

## Permissions

Every extension can read your Edit: track names, clips, notes, meters and so on. Anything more has to be asked for, and the install dialog lists exactly what it asks for in plain words. An extension that asks for nothing says "It only reads your project and doesn't ask for any permissions."

| The dialog says | What the extension can do |
|---|---|
| Change your project: tracks, clips, plug-ins, tempo and more | Edit anything in the Edit. |
| Control playback, the loop and the clip launcher | Start and stop playback, move the cursor, set the loop and launch clips. |
| Change app settings such as the colour scheme | Change how Waveform looks and behaves. |
| Render and analyse audio | Render parts of the Edit and measure audio, for example its loudness. |
| Read and write files in your project's folder | Use files in the folder the Edit is saved in, and the folders inside it. |
| Read files anywhere on your computer | Read any file. |
| Write files anywhere on your computer | Write any file. |

A few things never need a permission, and a few are never allowed:

- **Playing notes**: an extension can play notes on a track (Chord Pad's pads, for instance) without asking, because playing doesn't change the Edit. The notes are only recorded when you're recording into that track.
- **Files you pick**: when an extension asks you to choose a file or folder (Stem Export's folder button, for example), the file or folder you pick, and everything inside it, is the extension's to use until it's reloaded or Waveform closes. It needs no file permission for that. Next session it asks you again, with the chooser already open on the same folder.
- **Saving a file**: when an extension offers to save something (Score's exports, for example), you choose where in a save dialog, so it needs no permission.
- **The internet**: web extensions can't reach the internet at all. If one has a link to a web page, Waveform asks "Open this link in your browser?" and shows you the address before opening it in your web browser.

Without a file permission, an extension can only use files in the project's folder, and only once the Edit has been saved; until then it has to ask you to pick a folder.

### Approval Is Tied to the Files

Your approval covers the extension exactly as it was when you approved it. If any of its files change (you edit it, the Assistant updates it, or a new version is copied into its folder), it stops and waits until you approve it again, and *Settings > Extensions* shows its **Approve...** button. The approval dialog, **Allow this extension to run?**, lists the permissions again, so you can see if the new version asks for more.

Built-in extensions come approved with Waveform.

## Undo

Each thing you do with an extension is a single undo step, however many changes it makes. Humanising a whole MIDI clip with MIDI Tools, for example, is undone with one **Cmd + Z / Ctrl + Z**. Extensions only reading your Edit (updating a meter or a list of tracks) don't add anything to the undo history.

An extension can also keep its own data, such as notes or settings, in the Edit, so it is saved with the Edit and goes with it to another computer. That data isn't part of the undo history, so undoing something else never removes it.

In an extension with a web page, such as Score or Session Notes, **Cmd + Z / Ctrl + Z** and **Shift + Cmd + Z / Ctrl + Y** go to the page first. Anything the page doesn't use itself goes to Waveform, so they undo and redo your Edit. While you are typing in a text box, they undo your typing instead. Copy, cut, paste and select all work the same way: in a text box or on selected text they act on the text.

## When Waveform Stops an Extension

Waveform stops an extension that gets in your way:

- **It keeps Waveform busy for too long.** The limit is about a quarter of a second of the extension's own work, or 5 seconds for a whole action including the work it asks Waveform to do. Waiting for you in a dialog, for a render or analysis, or for a plugin or file to load doesn't count.
- **It keeps opening dialogs.** More than 8 in 10 seconds stops it.

A stopped extension's panel and its status in *Settings > Extensions* say why. It stays stopped until you click **Reload Extensions** there. If it keeps happening, the extension has a fault: click its **Copy Log** button and send the log to whoever made it, or ask the AI Assistant to look at it (see below).

Every dialog an extension opens is headed with the word Extension and its name, so you can tell it from one of Waveform's own.

### If Waveform Won't Start Properly

Hold **Shift** while Waveform starts to leave out the extensions you've installed for that session. The built-in ones still load. You can then disable or remove the one causing trouble in *Settings > Extensions*, and restart Waveform to load the rest.

If Waveform closes unexpectedly while it's loading one of your extensions, it switches that extension off the next time it starts and tells you. Switch it on again in *Settings > Extensions* to give it another try.

## Exporting and Sharing an Extension

To share an extension you've installed or built:

1. Open *Settings > Extensions*.
2. Click the extension's **Export...** button.
3. Choose where to save it. The file name defaults to the extension's name, on your desktop.

Waveform saves two files side by side: the `.wfext` file, and a `.png` preview image with the same name to post alongside it, for example in a forum or chat. The preview is the extension's own picture if it has one, otherwise a card that Waveform makes from its name, author, description and permissions.

Built-in extensions can't be exported.

## Building an Extension with the AI Assistant

The [AI Assistant](ai-assistant.md) can write extensions for you and change ones you've installed. Describe what you want in the **Assistant** tab, for example "make me a panel with a button that sets every selected clip's gain to -6 dB".

1. The assistant writes the extension's files and checks that it loads before showing it to you.
2. Waveform shows the same **Install extension?** (or **Update extension?**) dialog as for a downloaded file, listing what it asks to do.
3. Click **Install** to try it. Nothing is installed until you do, and when the assistant is changing an extension you already have, your current version keeps running until then.

The assistant can't install an extension or grant it permissions by itself, and it can't change an extension's id when updating it.

Built-in extensions can't be edited. If you ask the assistant to change one, it makes a copy with a new name and id instead, and installs that alongside the original. You can then disable the built-in one in *Settings > Extensions* if you only want your version.

If an extension isn't working, ask the assistant to check it: it can read the extension's recent log, which holds the messages and errors the extension reported, and fix what it finds.

Other AI apps on your computer, such as Claude Code or Codex, can build and update extensions in the same way through Agent Control, and you approve their extensions with the same dialog. See [Agent Control](agent-control.md).

To write one yourself, see [Writing Extensions](writing-extensions.md).

## ⚡ Things to Watch Out For

- **Editing an extension's files by hand stops it.** Any change to its files means it needs approving again. Click **Reload Extensions** after editing, then **Approve...**.
- **Feature Extensions is something else.** The **Feature Extensions** section of *Settings > File Locations* holds the downloadable packs that features such as [Stem Separation](stem-separation.md) use. It has nothing to do with the extensions in this chapter.
- **A folder you picked isn't remembered between sessions.** An extension that writes to a folder outside your project asks you to pick it again after Waveform restarts, even though the chooser opens on it.
- **Extensions follow the Edit's selection.** Many work on the selected track or clip, so if one seems to do nothing, check what's selected.

## Moving On

For what each built-in extension does, see [Built-in Extensions](built-in-extensions.md). To make your own by hand, see [Writing Extensions](writing-extensions.md). For working with the assistant in general, see [The AI Assistant](ai-assistant.md).
