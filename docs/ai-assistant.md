# The AI Assistant

The AI Assistant is a chat panel in the Browser where you can ask an AI for help with your Edit in plain language. You can ask it how Waveform works, have it generate MIDI or give production tips, and let it carry out actions for you, such as creating macros or assigning keyboard shortcuts. It keeps a memory between sessions, so over time it can remember how you like to work.

The assistant doesn't include an AI of its own; you tell it which AI service to talk to. That choice is called a **profile**, and Waveform comes with three ready-made ones (**OpenAI API**, **Anthropic API** and **ChatGPT (Codex)**). You can also add your own, including one that points at an AI model running on your own computer.

The profile decides more than the quality of the answers: it also decides where your messages go and who pays for them. The two cloud profiles that use an API key send your messages to that company and bill you for them; a local model keeps everything on your machine and costs nothing per message. Read [Privacy and Cost](#privacy-and-cost) before you rely on the assistant.

> 📝 **Note:** The AI Assistant is available in all editions. It needs a profile that can connect before it can respond. See [Getting Set Up](#getting-set-up) below.

## Getting Set Up

Before the assistant can do anything, two things have to be in place:

1. **Enable the assistant.** It is on by default. The **Enable AI Assistant** switch on the **Settings** tab's **AI** page (choose **AI** from the list on the left) is what makes the **Assistant** tab appear in the Browser, so check it's on if you can't see the tab.
2. **Pick a profile and give it what it needs.** On the same *Settings > AI* page, choose an **Active Profile**. What appears underneath depends on which one you picked.

The three built-in profiles need different things from you:

- **OpenAI API**: paste in an OpenAI API key. You get the key from your OpenAI account, and OpenAI bills you for what you use.
- **Anthropic API**: the same, using a key from your Anthropic account.
- **ChatGPT (Codex)**: no key at all. This one borrows the sign-in you already have from the Codex CLI or the ChatGPT desktop app, so if you're signed in to either of those on this computer, the assistant can use it. The **Codex Sign-in** row on the settings page tells you whether a sign-in was found.

You can also add your own profile pointing at any OpenAI-compatible server, which is how you run the assistant against a model on your own computer. See [Using a Local Model](#using-a-local-model) below.

The full details of the AI settings page (every profile setting, the connection test, and the buttons that open the assistant's files) are covered in [Reference: Settings > AI](reference-settings.md#ai). This chapter is about using the assistant once it's set up.

> 💡 **Tip:** Of the three built-in profiles, **ChatGPT (Codex)** is the quickest to get going with if you already have a ChatGPT subscription, because there's no key to create or paste. Be aware that it works by reusing another application's sign-in rather than through a published interface, so it can stop working without warning if that changes. The API key profiles are the more predictable choice.

If you open the Assistant tab before everything is ready, the panel tells you what's missing. With an API key profile it shows one of:

- *"API key missing, please enter on the settings page"*: you haven't entered a key yet.
- *"Validating API Key"*: Waveform is checking the key you entered.
- *"Invalid API key, please check on the settings page"*: the key was rejected; double-check it on the settings page.

With the **ChatGPT (Codex)** profile the equivalent messages talk about the sign-in instead, telling you that no Codex sign-in was found, that Waveform is checking for one, or that the one it found can't be used at the moment.

## Opening the Panel

Once it's enabled, the assistant appears as an **Assistant** tab in the Browser. Click it to open the chat panel. There's no keyboard shortcut for it; you open it from the Browser like its other tabs.

## Chatting with the Assistant

The panel works like any chat: type a request into the message box at the bottom and send it. The assistant replies in the conversation above, streaming its answer as it goes.

- **Send**: sends your request. You can ask questions ("how do I freeze a track?") or ask for actions ("create a four-bar drum pattern").
- **Cancel** (stop icon): takes the place of Send while the assistant is working. Click it to stop a long reply mid-stream. It also interrupts a local model that is still reading a long prompt.
- **New chat** (edit icon, top of the panel): begins a fresh conversation when you want to change topic and not carry the previous context along. (The `/clear` slash command does the same thing.)
- **Load** (history icon, top of the panel): your chats are saved automatically. Click the icon and pick an earlier conversation from the list to pick up where you left off or look back at something the assistant told you. Each chat gets a title written by a fast model from the same provider as the conversation, so a conversation with a local model stays local.

While the assistant works, a step list in the conversation shows what it is doing. Its heading reads *Working*, *Choosing a model* or *Thinking*, and any step that takes more than a moment gets its own line with a running time, such as *Searching the manual*, *Running a script* or *Working on a Cmajor patch*. Only the latest five steps stay in view; click *+N earlier steps* to see the rest. When the reply is finished the list folds up into one line showing how long the turn took and how many steps failed, if any. Click it to open the list again.

The assistant remembers which actions it took in its earlier replies in the same conversation, so you can refer back to them ("undo the reverb you added", "do the same on the bass track") and it knows what it did.

While the panel has keyboard focus, Waveform's keyboard shortcuts keep working, so you can press Space to play or stop without clicking back into the Edit. Only the message box keeps the keys for itself while you are typing in it.

### Attaching Audio

You can give the assistant an audio file to work with, for example a reference track to compare your mix against, or a recording to turn into an instrument with [Sound Match](#sound-match). There are three ways to attach one:

- Click the **Attach audio files** button (the paperclip, next to the message box) and choose one or more files.
- Drop a file onto the panel from Finder or Explorer. The message box is highlighted while you drag over it. A file dropped this way can be up to 50 MB.
- Drag an Audio clip from your Edit, or a sample from the Browser, onto the panel. A clip attaches its source file.

Each attached file appears as a chip above the message box. Click the **x** on a chip to remove it before you send. The files are sent along with your next message, and the assistant can read them.

![](images/ai-assistant-attach-audio@2x.png)

*An audio file attached to a message, ready to send*

The assistant can only open audio you have attached, files in your Project folder, its own renders, the source files of your clips and items from your library. If it asks for a file it can't open, attach it.

You can also choose which AI model answers you. The **Model** selector below the message box lists the active profile's models by name, and then, underneath, the models from any other profile that's currently working, written as *profile: model*. For the **OpenAI API**, **Anthropic API** and **ChatGPT (Codex)** profiles the list shows every chat model your account can use, so new models appear as soon as they are released. Picking a model from another profile sends only this conversation there, without changing your active profile. Use this to ask one hard question of a cloud model while everything else stays local.

The selector also includes an **Auto** option (the default), which lets Waveform pick a suitable model for each message automatically. When you choose a specific model instead, two more controls appear beside it so you can tune how the assistant responds:

**Reasoning** (Choices: Minimal, Low, Medium, High): How much effort the model spends thinking before it answers.

**Temperature** (0-2): How varied the answers are. Lower values give more predictable replies. (Default: 0.7)

Both are hidden while **Model** is set to **Auto**, because Auto decides them for each message.

### Auto Mode Routing

Left alone, **Auto** picks a sensible model from your active profile for each message. You can also tell it which profile and model to use, by sorting requests into three sizes on the *Settings > AI* page: **Fast Requests**, **Standard Requests** and **Heavy Requests**. Each can be pinned to a specific model on a specific profile, or left on **(Automatic)**. The automatic Fast, Standard and Heavy models move up to the newest version of each model as it becomes available.

This makes a mixed setup worthwhile. Pin the fast and standard tiers to a model running on your own computer and the heavy tier to a cloud model: everyday chat then costs nothing and never leaves your machine, while the hard requests still go to a capable model. Any tier you leave on **(Automatic)** uses your active profile.

## Using a Local Model

Instead of a cloud service, the assistant can talk to an AI model running on your own computer. Nothing you type leaves the machine, and there's nothing to pay per message. The trade-off is that you have to run the model yourself, and a model small enough to run comfortably on a laptop won't be as capable as the large cloud ones.

You need two things: a program that serves a model over an OpenAI-compatible interface, and a profile in Waveform pointing at it.

1. **Install and start a local server.** [LM Studio](https://lmstudio.ai) is the friendliest starting point; [Ollama](https://ollama.com), llama.cpp and vLLM all work too. Whichever you use, load a model and start its local server, then note the address it's listening on, typically something like `http://localhost:1234/v1`.
2. **Give the model enough context.** The assistant sends the model a substantial system prompt plus information about your Edit, so a model loaded with a small context window will fail as soon as a conversation gets going, and the error won't obviously point at the cause. Load it with **at least 16k tokens of context; 32k or more is better**. In LM Studio this is a setting on the model itself, not on the server.
3. **Add a profile in Waveform.** On the *Settings > AI* page, click **Add Profile**, give it a name, and paste the server's address into **Server URL**. Leave **API Dialect** on **OpenAI-compatible (Chat Completions)** unless your server specifically supports the newer Responses API.
4. **Test it.** Click **Test Connection**. The **Connection Status** row tells you whether Waveform can reach the server and lists the models it found. It also warns you if a loaded model's context window is too small to be usable, which is the most common thing to get wrong.

Once it's connected, select the profile as your **Active Profile** to use it for new chats, or leave a cloud profile active and route individual conversations or auto-mode tiers to the local one.

> 📝 **Note:** How well this works depends almost entirely on the model you load. The assistant asks a lot of whatever it's talking to (following instructions carefully and calling Waveform's own functions correctly), and small models can struggle with that even when the connection is perfect. If the assistant behaves oddly on a local model but fine on a cloud one, try a larger model before assuming something is broken.

## Slash Commands

Typing a `/` at the start of your message brings up slash commands: shortcuts for common requests. The built-in commands are:

- **`/help`**: asks the assistant to describe the kinds of things it can help you with.
- **`/info <topic>`**: get detailed information about a specific topic.
- **`/clear`**: start a new conversation.
- **`/generate_midi <description>`**: generate a MIDI sequence from a description you give it.
- **`/production_tips <topic>`**: get production tips on a topic.
- **`/mixcheck <platform>`**: measure your mix and check it's ready for release. Name a platform, such as *Spotify*, *Apple Music* or *broadcast*, or leave it out for streaming defaults. See [Checking Your Mix](#checking-your-mix) below.

You can also add your own commands. Anything you put in your custom commands folder becomes a slash command the assistant recognises, alongside the built-in ones. To open the folder, go to *Settings > AI*, and under **Assistant Files** click **Slash commands** on the **Show Commands** row.

## Working with the Results

When the assistant produces something you can use in your Edit (a MIDI sequence, a plugin preset, or a loop or sample), it appears as a draggable result chip in the conversation. Drag the chip out of the chat and drop it onto a track, as you would drag an item out of the Browser. For example, a generated MIDI sequence drops onto a track as a new MIDI clip.

If the assistant produces a script, the chip gives you the choice of running it straight away or saving it to your library to keep for later.

## Approving and Undoing Changes

Before the assistant runs a script that changes your project, Waveform shows *Allow the Assistant to change your project?* with the whole script. Click **Allow** to run it or **Don't Allow** to refuse. Scripts that only read your Edit run without asking, and so do scripts you run yourself.

Tick **Don't ask again (you can change this in Settings > AI)** to stop being asked. To turn the question back on, switch on **Confirm Assistant Changes** on the *Settings > AI* page. (Default: on)

Every script the assistant runs is one undo step, however many changes it makes, so one Undo (Cmd + Z / Ctrl + Z) takes the whole of it back. When the assistant edits the notes in a MIDI clip, any notes you have muted are kept.

## What the Assistant Can Do

Beyond answering questions, the assistant can act on Waveform and your Edit for you. It can:

- Search the user manual to answer "how do I..." questions.
- Generate MIDI sequences from a description.
- Offer production tips.
- Create and run macros (the same JavaScript macros described in the [Macros](macros.md) chapter).
- Assign and remove keyboard shortcuts.
- Search your library for presets, loops, and samples.
- Manage its own slash commands and Skills (reusable abilities you can give it).
- Read and write a persistent memory file so it can remember things across sessions.
- Render your Edit and measure how it sounds. See [Checking Your Mix](#checking-your-mix) below.
- Build Cmajor audio effects and instruments <span class="pro">PRO</span>, in Waveform Pro. See [Building Cmajor Plugins](#building-cmajor-plugins) below.
- Build an instrument that sounds like a recording you give it <span class="pro">PRO</span>, in Waveform Pro. See [Sound Match](#sound-match) below.
- Create and change extensions <span class="pro">PRO</span>, in Waveform Pro. See [Building Extensions](#building-extensions) below.

## Checking Your Mix

The assistant checks your Edit by rendering it and measuring the result. It renders to a temporary file, analyses it and deletes it, so nothing is added to your Edit. While it renders, a "Rendering..." overlay with a **Cancel** button covers the Edit, and you can't change the Edit until the render finishes. If you close the Edit or quit while it's rendering, Waveform asks whether to stop the render first. It can measure:

- **The whole mix**, e.g. "how loud is my mix?"
- **A section**, e.g. "check the chorus from bar 33 to 49".
- **Stems**, e.g. "which track is making the low end muddy?" It renders each track separately and compares them.
- **One track on its own**, with any sidechains still feeding it.
- **An existing audio file**, such as a reference track you want to compare against.

For each render it reports:

- **Loudness**: integrated LUFS, maximum momentary and short-term loudness, loudness range, true peak, sample peak and clipped samples.
- **Dynamics**: crest factor and peak-to-loudness ratios, which show how compressed the mix is.
- **Spectrum**: the balance of low, mid and high frequencies, plus build-ups over time.
- **Stereo field**: correlation, width, balance, mono loss, and whether the low end is safely mono.

It compares these with the targets for where the music is going. Streaming services mostly aim for around -14 LUFS with true peak below -1 dBTP (Apple Music -16 LUFS), broadcast for -23 or -24 LUFS, and club tracks run much louder. Tell it the destination, or it assumes streaming.

The quickest way in is **`/mixcheck`**. It measures the whole mix and reports loudness, true peak, dynamics, spectral balance and mono compatibility against your release target, leading with the biggest problem. Add a platform to check against a specific target, e.g. `/mixcheck Apple Music`.

You can also ask it to fix what it finds, for example "bring the mix up to -14 LUFS" or "tame the harshness in the vocal". It makes small, undoable changes, measures again and shows you the numbers before and after, so you can tell whether each change helped. Always listen to the result too: the numbers show whether a mix meets a target, not whether it sounds good.

> 💡 **Tip:** To watch the same readings live while you mix, put a **Loudness Meter** on the Master track. See [Loudness Meter](utility-plugins.md#loudness-meter) in the Utility Plugins chapter.

## Building Cmajor Plugins <span class="pro">PRO</span> { #building-cmajor-plugins }

> 📝 **Edition:** Waveform Pro, on macOS (Apple Silicon) and Windows. It isn't available on Intel Macs or Linux.

The assistant can write audio effects and instruments for you in the Cmajor language and load them into your Edit.

Describe what you want in plain language, for example "Build me a Cmajor tremolo effect and put it on my first audio track". The assistant then:

1. Creates a new patch in the `cmajor-patches` folder inside your Project folder, so the patch stays with the Project when you move or archive it.
2. Writes the DSP code, spreading a large patch across several files, and adds a custom UI if you ask for one.
3. Compiles the patch, reads any errors and fixes them itself.
4. Loads the finished plugin on a track.

A custom UI fills the plugin window and scales with it. If a custom UI can't load, the assistant is told, so it can fix it rather than leaving you with an empty window. In the step list, each build run shows as one *Working on a Cmajor patch* row.

The assistant can look at the plugin views it builds when the model reads images. On a profile you have added yourself, such as a local model, turn on **Model Reads Images** in *Settings > AI* only if the model is a vision model; a model that can't read images rejects them.

Once a patch exists you can open and use it like any other Cmajor patch. It is listed in the **Project Cmajor Patches** folder of the plugin selector and the Browser, so you can add it to other tracks in the Project. See [Cmajor Patches](using-plugins.md#cmajor-patches).

## Sound Match <span class="pro">PRO</span> { #sound-match }

> 📝 **Edition:** Waveform Pro, on macOS (Apple Silicon) and Windows. It isn't available on Intel Macs or Linux.

Sound Match builds a playable Cmajor instrument that sounds like a recording you give it, then adds controls for exploring the sounds around the match. It works best on single notes of synth sounds: basses, leads, plucks, pads, simple keys and percussion. Acoustic, sampled or heavily processed sounds come out as approximations, and the assistant tells you so up front.

To match a sound:

1. Attach a recording of a single note (see [Attaching Audio](#attaching-audio)), or select an Audio clip that holds one.
2. Ask for an instrument, for example "make a synth that sounds like this" or "turn this bass into an instrument I can play".
3. Wait while it works. The assistant measures the recording first and describes it in a sentence: the note, the shape of its envelope, whether it is bright or dull, and whether it is noisy or pure. It then builds a synth, plays it, compares the result with your recording and adjusts it, many hundreds of times over.
4. Play the instrument it loads onto a track. Try the original note first.

The whole match takes several minutes. For most synth sounds a first version is ready to play after about a minute, while the assistant carries on refining it. When it finishes, it tells you how close the match is, what still differs, and what each of the instrument's controls does. The patch is saved in the `cmajor-patches` folder of your Project like any other patch the assistant builds.

> 📝 **Note:** Sound Match matches one note at a time. If your recording holds a chord, a melody, a loop or a full mix, the assistant explains this and asks for a single note instead. If the note you want is inside a longer part in your Edit, ask it to render just that note first. To play a chord with the matched sound, match one note of it, then play the chord on the instrument.

### The Matched Instrument's Controls

The instrument's window shows its controls in sections, with a keyboard underneath and a **Reset** button at the top that puts every control back to the match.

![](images/ai-assistant-sound-match-instrument@2x.png)

*An instrument built by Sound Match, with its macros, Morph and Source sections*

**Macros**: Knobs named after what they do to the sound, each moving several of the synth's settings at once. Only the macros that make a difference to this particular sound appear. At the centre position each one leaves the sound as matched.

- **Brightness**: How bright or dull the tone is.
- **Bite**: How sharp the attack is.
- **Body**: How long the note sustains and rings on.
- **Air**: How breathy or noisy the tone is, against how pure.
- **Motion**: How much vibrato, tremolo and sweep there is.
- **Grit**: How rough, buzzy or metallic the tone is.

**Morph X** and **Morph Y** (in the **Morph** section): Blend towards other good matches the search found along the way, for a related sound with a different flavour. Not every instrument has both.

**Character** (0-2): Scales how far the macros and Morph move the sound away from the match. At 0 you hear the plain match whatever they are set to, and above 1 their changes are exaggerated. (Default: 1)

**Variation** and **Seed** (in the **Vary** section): **Variation** sets how far to nudge the synth's settings away from the match at random, and **Seed** (0-99) picks which random variation you hear. Keep a **Seed** you like and the same variation comes back.

**Synth**: Click this bar at the bottom to show the synth's own settings, starting at the values the match found. For the built-in Inspire synth, which the assistant uses for most synth sounds, they are grouped like a hardware synth's panel (**Osc A**, **Osc B / FM**, **Unison**, **Partials**, **Noise**, **Transient**, **Filter**, **Amp Envelope**, **LFO**). For other instruments they are in an **Advanced** section.

### Layering the Original Recording

The assistant offers to put your original recording inside the instrument as a layer, which adds a **Source** section:

**Source Mix** (0-1): Blends the original recording in with the synth. Use it to add the real attack or texture of the recording on top of the synth. (Default: 0)

**A/B Source**: Switches between the synth and the original recording on its own, so you can compare the two at the same note.

The layer stores your recording inside the patch. Before you share the patch with anyone, ask the assistant to remove the source audio from it.

## Building Extensions <span class="pro">PRO</span> { #building-extensions }

> 📝 **Edition:** Waveform Pro.

The assistant can write an extension for you, or change one it made earlier, from a description such as "make me an extension with a button that duplicates the selected track and mutes the original". Nothing it writes runs until you approve it: Waveform shows *Install extension?* (or *Update extension?*) with the extension's name, description and the permissions it asks for. Click **Install** to accept it or **Cancel** to throw it away. Once installed, the extension works like any other. See [Extensions](extensions.md).

## What the Assistant Can See

To keep its help relevant to what you're doing, the assistant is given context about your Edit with each message. This typically includes the tempo and time signature, the key and scale, the Chord track's progression, arranger sections, whatever clip or plugin you currently have selected, and the contents of the Edit's **Info** field. This is why it can answer questions like "what key is this in?" or act on "the selected clip" without you having to spell everything out.

The strip at the top of the panel shows the selection being sent: *Selected MIDI clip* or *Selected plugin*, followed by its name and track. When neither is selected it reads *Additional context to use based on selection*.

If you're using one of the cloud profiles, this context is part of what gets sent to the provider along with your message. See [Privacy and Cost](#privacy-and-cost) below.

## Persistent Memory

The assistant keeps a memory file on disk where it stores notes it has decided are worth remembering between conversations. This is how it can carry context from one session to the next. You can open the memory file yourself from *Settings > AI* (the **Persistent memory** button on the **Show Memory** row, under **Assistant Files**) to see, edit, or clear what it has remembered.

## Privacy and Cost

Privacy and cost both depend on which profile you have selected.

> ⚠️ **Privacy:** With a cloud profile (**OpenAI API**, **Anthropic API** or **ChatGPT (Codex)**), each message you send, along with the Edit context described above (which can include notes on the selected clip, information about plugins, and the contents of the assistant's memory), is sent over the internet to that company. This data leaves your computer. Don't put anything in the chat, or in places the assistant can read, that you wouldn't be comfortable sending to them. With a profile pointing at a server on your own machine, none of this leaves your computer. The ChatGPT sign-in used by the **ChatGPT (Codex)** profile is only ever sent to ChatGPT, whatever server address a profile names.

> ⚠️ **Cost:** The **OpenAI API** and **Anthropic API** profiles use your own API key, and those companies bill you directly for what you use, typically per amount of text processed. **ChatGPT (Codex)** draws on your existing ChatGPT subscription and its limits rather than a separate bill. A local model costs nothing per message. In none of these cases does Waveform run an AI service of its own or absorb the cost: whatever you use is between you and whoever provides it.

## Moving On

To let AI apps outside Waveform, such as Claude Code or Codex, work in your Edit, see [Agent Control](agent-control.md).
