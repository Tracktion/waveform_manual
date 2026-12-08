# Agent Control

Agent Control lets AI apps you already use on your computer work in the Waveform you have open. Claude Code, Claude Desktop, Codex, the ChatGPT desktop app and other apps that support MCP (the Model Context Protocol, a common way for AI apps to use other programs) can look up Waveform's scripting functions, run scripts in your Edit, use your extensions and take pictures of what they have built. You ask the agent in its own app, for example "add a reverb bus for the snare in Waveform", and it carries the request out in Waveform.

This is separate from the [AI Assistant](ai-assistant.md), which is the chat panel inside Waveform. The assistant runs on a profile you set up in Waveform; an agent is somebody else's program, running on its own AI service, so Waveform shows you what it wants to change before it happens.

> 📝 **Note:** Agent Control is available in all editions. It is off until you turn it on.

## Turning Agent Control On

Go to *Settings > AI* and switch on **Enable Agent Control**, under the **Agent Control** heading. While it is off, no agent can reach Waveform, even one you have already connected.

![](images/agent-control-settings@2x.png)

*The Agent Control and Connect Agents settings*

**Enable Agent Control**: Lets AI agents on this computer look up the scripting functions and run scripts in Waveform. (Default: off)

**Confirm Agent Changes**: Asks before an agent runs a script or uses an extension that changes your project. It is separate from **Confirm Assistant Changes**, so turning the assistant's question off leaves this one on. (Default: on)

## Connecting an Agent

Each agent app needs to be told how to find Waveform once. The **Connect Agents** section of *Settings > AI* does this for you, with one button per app:

| Setting | Button | What it does |
|---|---|---|
| **Install for Claude Code** | **Claude Code** | Installs a skill that tells Claude Code how to reach this Waveform. |
| **Install for ChatGPT Work** | **ChatGPT Work** | Installs the same skill where ChatGPT Work and the Codex CLI look for it. A plain ChatGPT chat doesn't load skills, so use Work. |
| **Add to Claude Desktop** | **Claude Desktop** | Makes a Claude Desktop extension for this Waveform and opens it in Claude Desktop, which asks you to install it. |
| **Show MCP Settings** | **Other apps** | Shows the MCP server settings to copy into the settings of the ChatGPT desktop app, Codex or any other app that supports MCP. |

After you click a button, Waveform tells you what it did. Then:

1. Make sure **Enable Agent Control** is on.
2. Start a new session or chat in the agent app, so it picks up the new skill or server.
3. Ask it to do something in Waveform.

The agent works on the Edit you have in front. If no Edit is open, it can look things up but can't change anything.

> 💡 **Tip:** The connection points at the Waveform you set it up from, so the agent always uses the scripting functions of the version you have installed. If you move or reinstall Waveform, click the button again.

## Approving Changes

With **Confirm Agent Changes** on, Waveform asks you before an agent changes your project. The question always appears in Waveform, never in the agent's app, so the agent can't answer it for you. Scripts that only read your Edit, such as looking up the tempo or the names of your tracks, run without asking.

### Scripts

When an agent wants to run a script that changes your project, Waveform shows *Allow an AI agent to change your project?* with the whole script. Read it, then click **Allow** to run it or **Don't Allow** to refuse. A long script is shown in a scrolling box, and the message tells you how many lines it has. The agent is told if you refuse.

![](images/agent-control-approval@2x.png)

*Waveform asking before an agent runs a script*

Unlike the assistant's question, this one has no "Don't ask again" box. To stop being asked, turn **Confirm Agent Changes** off in *Settings > AI*.

### Several Changes at Once

For a request that takes several steps, an agent can ask for them all in one go. Waveform then shows *Allow an AI agent to make these changes?* with the agent's own description of what it is going to do. If you click **Allow**:

- You aren't asked about each script it runs for that request.
- It stops when the agent says it has finished, after two minutes without doing anything, or when you close or switch away from the Edit.
- One Undo takes all of its changes back.

Here you are trusting the agent's description rather than reading each script, so only allow it for requests you made yourself. You can see what it runs, and stop it, from the [activity indicator](#the-activity-indicator).

### Extensions

An agent can use your installed [extensions](extensions.md) by calling the functions they offer. There is no script to show for this, so before an agent calls an extension that can change your project, Waveform shows *Allow an AI agent to use this extension?*, naming the extension and showing the function and the values it passes. Tick **Allow this extension until Agent Control is turned off or Waveform quits** to stop being asked about that extension for the rest of the session. If the extension is updated, you are asked again.

An extension that only reads your project, and asks for no permissions, is used without a question. An agent moving a control on an extension's panel isn't asked about either.

## The Activity Indicator

While Agent Control is on, a small indicator sits next to the CPU meter at the top right of the main window. It is dim when nothing is happening and lights up while an agent is running a script, calling an extension or has a set of changes in progress. Hover over it to see what the agent said it is working on.

Click it to open its menu:

- **Working on:** followed by the agent's description, when a set of changes is in progress, and **Stop This Task (ask me about any further changes)**. Stopping it means the agent's next script is asked about on its own again. It doesn't interrupt a script that is already running.
- **Recent**: the last 12 things agents have done, newest first, with the time, a short label, *(in a task)* if it was part of a set of changes, and *failed* if it didn't work. Pictures an agent has taken are listed here too.
- **Turn Agent Control Off**: switches Agent Control off straight away.

![](images/agent-control-indicator-menu@2x.png)

*The activity indicator's menu, listing what an agent has done*

The indicator doesn't appear at all while Agent Control is off.

## Undoing an Agent's Changes

Each script an agent runs is one undo step, so one Undo (Cmd + Z / Ctrl + Z) takes back everything that script did. A set of changes you allowed in one go is a single undo step too.

## Turning Agent Control Off

Switch **Enable Agent Control** off in *Settings > AI*, or choose **Turn Agent Control Off** from the activity indicator. This disconnects every agent at once. A script that is running stops before it makes any further changes, and a question it was waiting on is closed. Changes it had already made stay in your Edit, and Undo takes them back as usual.

## Agents and Extensions <span class="pro">PRO</span> { #agents-and-extensions }

> 📝 **Edition:** Waveform Pro.

Besides using the extensions you have, an agent can write a new extension or change one it made earlier, the same way the AI Assistant can. Nothing the agent writes runs until you approve it: Waveform shows *Install extension?* (or *Update extension?*) with the extension's name, description and the permissions it asks for. Click **Install** to accept it or **Cancel** to throw it away. See [Extensions](extensions.md) for what extensions are and how permissions work.

## Agents Taking Pictures

An agent can't see your screen, so it can ask Waveform for a picture to check its work. It can take a picture of:

- **An extension's panel**, as you have it open, or of a hidden copy if the panel isn't open, so your layout isn't disturbed.
- **A Cmajor plugin's view**, while it is building a Cmajor plugin for you.
- **The Waveform window**, or the dialog in front of it.

Taking a picture changes nothing, so you aren't asked about it, but each one is listed in the activity indicator's menu. Because a picture of the window shows whatever is on screen, Waveform refuses to take one while the **Settings** tab or a password or sign-in box is showing, as they can hold API keys and licence details. A third-party plugin's own window is left blank in the picture.

## ⚡ Things to Watch Out For

- **What the agent reads leaves Waveform.** Anything an agent reads from your Edit, including pictures, goes to the AI service that agent app uses, under that app's own terms and costs. Waveform's AI profiles and [Privacy and Cost](ai-assistant.md#privacy-and-cost) settings don't apply to it.
- **Undo doesn't cover everything.** A track's level and mute changed by an agent aren't put back by Undo, so check them by ear and eye.
- **A set of changes takes in your own edits too.** While a set of changes is in progress, anything you change in the Edit joins its undo step. Let the agent finish, or stop the task, before you carry on editing.
- **Pictures of web-based panels** aren't available on Linux, and the window picture has gaps where they would be.

## Moving On

To use AI inside Waveform itself, see [The AI Assistant](ai-assistant.md). To write or install extensions, see [Extensions](extensions.md).
