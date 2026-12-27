<div align="center">

# ShaetherLm

**Your AI workspace for Windows · Work, create, play**

Chat with a local or cloud model, give an agent a task, and pick up where you left off. Documents, web research, voice and memory come together in one free, multilingual desktop app.

**[Download 1.7.0 · Portable EXE ↓](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.7.0/ShaetherLm.1.7.0.exe)** · **[Microsoft Store](https://apps.microsoft.com/store/detail/9N9F1X8LKFG0?cid=DevShareMCLPCS)** · [Release notes](https://github.com/sebast242-creator/ShaetherLm/releases/latest) · [User guides](#user-guides)

</div>

[![ShaetherLm workspace with message capsules, Mood Pulse in Vision mode and the conversation library](images/NEW%20WORKSPACE.1.6.png)](images/NEW%20WORKSPACE.1.6.png)

## What's new in 1.7.0

- **Faster, lighter workspace** — Modular desktop code, smoother long conversations and on-demand loading of voice, PDFs and equations.
- **Vision 2.1** — A more natural gaze follows typing and pauses, with new expressions and transitions that yield to listening, speech and agent activity.
- **Agent and memory controls** — Repeated tool-cycle protection, configurable long-command handling, and independent A/B/C long-term memory profiles.
- **More flexible Strata** — Start and stop servers from Settings, switch models, see reasoning effort in the console, and configure context up to 512,000 tokens where supported.

[Explore all ShaetherLm features · English / Français](https://github.com/sebast242-creator/ShaetherLm/blob/main/Description%20ShaetherLM%20EN%20FR.md)

### Strata Console

Open **Memory → Engine diagnostics → Console Strata** to follow prompt processing and generation, check the Loop setting, monitor hardware usage and review the last five requests. If Strata disconnects, the console marks the last readings as out of date and retries automatically.

<a href="images/EngineDiagConsole%20ON.png"><img src="images/EngineDiagConsole%20ON.png" width="560" alt="Strata Console showing live prompt reading, Loop T=3 and the five most recent requests, next to Memory"></a>

*[Strata Console · Click to enlarge](images/EngineDiagConsole%20ON.png)*

## Get started

1. **Get the app.** Download the portable Windows EXE or install ShaetherLm from the Microsoft Store. Store updates follow their own release schedule.
2. **Choose your model.** Open **Settings → Connection** and configure a local engine or an online provider. Engines, models and access are set up separately.
3. **Choose your Workspace.** In **Settings → Assistant**, select the folder for your assistant’s files. Save your settings, then chat, attach a document or enable **Agent**.

**Try asking** “Read the notes in my project folder and suggest two ways to organize them. Leave the files untouched.” Then right-click the reply and choose **Create branch here** to explore one idea.

### Choose where your model runs

| Engine or service | What it offers |
| --- | --- |
| **Strata** | Local inference using GPU memory, system RAM and SSD, with optional [Qwen4 Abliterated Loop kits](#optional-windows-kits--qwen4-35b-abliterated-loop). |
| **Ollama / BeeLlama** | Connect to a local model server. Ollama also provides cloud models with the appropriate account. |
| **OpenAI / Anthropic / compatible APIs** | Connect to a hosted model or compatible endpoint. OpenAI supports an API key or sign-in with an eligible ChatGPT account. |

Model availability and tool support depend on your chosen backend and model. Online services may require an account, API key or subscription.

## Optional Windows kits · Qwen4 35B Abliterated Loop

Choose **IQ4_XS**, **Q5_K_XL** or **Q6_K_XL** for local inference with **Strata 0.2.42** (Control and q4-lite CUDA 13 engine 0.1.94). The kits are separate from the app.

**[Compare performance and download a Windows kit →](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.7.0#user-content-qwen4-kits)**

**Agent-Venus 35BA3B Q5_K_M · Windows Kit v1.0** — Run text, coding tools and image analysis locally with Strata 0.2.44. The Vision kit starts at 65,536 tokens on port 8200 and uses a BF16 projector on the CPU. It runs without Loop or desktop control. A fresh install needs 115 GiB free on SSD. Already have the text kit? Run `REUSE-TEXT-KIT.cmd` in the new Vision folder to share weights. The local conversion of [bartowski’s GGUF](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF) requantizes twelve expert tensors to Q8_0 with some loss of precision. [Get the Vision kit](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.7.0) · [Installation guide](https://github.com/sebast242-creator/Agent-Venus-35BA3B-Q5-K-M-Strata-for-Windows)

**Meta Muse-Glimmer 1.5 30B GSQ-RCO IQ3_S** — [Windows kit v1.0](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.7.0).

## Work with your assistant

- **Chat and collaborate.** Read Markdown, code, tables, LaTeX equations and clickable links. Jump to earlier messages in the conversation library. The compact controls sit beside the message box. Click **Context** above them to jump to the latest message.
- **Delegate with Agent mode.** Give the assistant a goal and let it work through several steps. Send a clarification while it works, or use **STOP** to request an interruption.
- **Work with files and documents.** Search and edit workspace files, read PDFs by page or section, inspect Word and Excel documents, create PDFs and apply targeted patches. Run Python or approved commands through the app’s execution controls.
- **Research on the web.** Choose DuckDuckGo, Brave or Ollama Web. Video transcription depends on the source. A companion utility supports YouTube and Odysee.
- **Speak, listen and show an image.** Use Groq Whisper for dictation, compatible Groq vision models for image analysis and Microsoft Edge TTS for speech. Follow the text, pause and resume playback.
- **Reuse methods and workflows.** Activate skills for a task or connect an optional n8n instance to trigger workflows you authorize.
- **Set a reminder for the agent.** For example, schedule “Check the build log and summarize any errors” every 30 minutes. If the agent is still working at the 30-minute mark, Gong tries again at 60 minutes. Click the amber indicator on **Send** to check the countdown, restart the timer or cancel it.

Large tool outputs are saved in the Workspace while concise excerpts stay in the model’s context. The agent can return to the full output when needed.

[Read the full ShaetherLm feature overview (EN / FR)](https://github.com/sebast242-creator/ShaetherLm/blob/main/Description%20ShaetherLM%20EN%20FR.md)

<details>
<summary><strong>See Agent at work and explore the settings</strong></summary>

![Aether working through a task in Agent mode](images/Aether%20working.png)

[Assistant settings](images/settings%20assistant.png) · [Skills](images/settings%20skills.png) · [Services](images/settings%20services.png) · [n8n](images/settings%20n8n.png)

</details>

## Pick up where you left off

Open **Sessions** to resume a saved chat. **Checkpoints** capture your progress, and manual or automatic **context cleaning** summarizes earlier exchanges to make room for new work.

### Try another direction

1. Right-click your message or a completed reply and select **Create branch here**. Give the branch a name. It includes the conversation up to that message.
2. Expand the conversation in **Sessions**. Right-click a branch to rename it, change its color or move it to the Workspace trash. Remove any sub-branches first.
3. Choose **From** followed by the parent’s name to return to the original message. From a sub-branch, this takes you up one level.

**Branches share Workspace files and optional long-term memory.** Returning to a parent conversation or deleting a branch leaves file edits and saved memories in place.

At startup, ShaetherLm preselects your last session when available and shows its memory profile (Default, A, B or C). Select **Continue** to resume, or choose another session or a new chat.

Long-term memory is off by default for new profiles. ShaetherLm remembers your choice. You can review proposed memories against their sources, edit or remove entries, and pin useful details.

<details>
<summary><strong>Session and memory screenshots</strong></summary>

| Choose a session at startup | Review long-term memory |
| --- | --- |
| [![Startup memory and session picker](images/memory%20at%20startup.png)](images/memory%20at%20startup.png) | [![Long-term memory with sources and editing controls](images/long%20term%20memory.png)](images/long%20term%20memory.png) |

[Memory settings](images/settings%20memory.png)

</details>

## Mood Pulse · Presence, HAL, Iris and Vision

Mood Pulse accompanies the tone expressed by the assistant. Enable it and click the glass porthole while the assistant is idle to switch between four appearances: **Presence, HAL, Iris and Vision**.

The mandala contracts into HAL’s lens, and a ring of light reveals Aether in Vision mode.

In **Vision**, Aether breathes gently at rest and while thinking. Move the pointer across the glass to guide her gaze and see the reflections shift. Tap several times while she thinks to see her wink, raise an eyebrow, roll her eyes and briefly close them. These animations run locally without extra calls to the model.

Choose **Read aloud from here** to replay a reply with its expression when the conversation still contains that information.

<table>
<tr>
<td align="center"><a href="images/moodpulse%20thinking.png"><img src="images/moodpulse%20thinking.png" width="155" alt="Mood Pulse in Presence mode"></a><br><strong>Presence</strong></td>
<td align="center"><a href="images/HAL%20MOOD.png"><img src="images/HAL%20MOOD.png" width="155" alt="Mood Pulse in HAL mode"></a><br><strong>HAL</strong></td>
<td align="center"><a href="images/moodpulse%20iris.png"><img src="images/moodpulse%20iris.png" width="155" alt="Mood Pulse in Iris mode"></a><br><strong>Iris</strong></td>
<td align="center"><a href="images/moodpulse%20vision.png"><img src="images/moodpulse%20vision.png" width="155" alt="Aether’s portrait in Vision mode"></a><br><strong>Vision</strong></td>
</tr>
</table>

<details>
<summary><strong>More Mood Pulse expressions and the Vision workspace</strong></summary>

<table>
<tr>
<td align="center"><img src="images/moodpulse%20wonder%20joy---%20playfull.png" width="135" alt="Playful Mood Pulse pattern"><br>Playful</td>
<td align="center"><img src="images/mood%20pulse%20-%20joie%20tendresse%20attentive.png" width="135" alt="Attentive Mood Pulse pattern"><br>Attentive</td>
<td align="center"><img src="images/moodpulse%20thinking2.png" width="135" alt="Mood Pulse while thinking"><br>Thinking</td>
</tr>
</table>

[![ShaetherLm workspace with Vision active](images/Aether%20working.png)](images/Aether%20working.png)

</details>

## An adventure at your table

In **RPG mode**, the assistant becomes your game master. Create a character, roll dice and resume saved games. Discover **Les Trois Coups de la montagne**, the included French-language adventure, or import another scenario as a ZIP.

[![RPG adventure picker with adventures and saved games](images/RPG%20CHOSE%20A%20ADVENTURE.png)](images/RPG%20CHOSE%20A%20ADVENTURE.png)

<details>
<summary><strong>Free adventures to adapt · Français / English</strong></summary>

**Français**

- [Astrenor](https://astrenor.com/fr/telechargements.html) — *L’Académie des aventuriers* pour débuter, ou *Sur la piste de l’artefact* pour une campagne en quatre parties.
- [Le Tombeau de la Fée Mégissière](https://balthazar-rebel.itch.io/tomb-of-the-fey-fellmonger-fr) — un court donjon pour Cairn, avec une carte et des rencontres à négocier.

**English**

- [Trouble in Twin Lakes](https://cairnrpg.com/adventures/first-party/cas-1/) — a Cairn investigation into a string of disappearances.
- [The Haunting](https://www.chaosium.com/cthulhu-quickstart/) — a haunted-house investigation included in the *Call of Cthulhu* Quick-Start Rules.

Prepare a ZIP containing `joueur.md`, `histoire.md`, `regles.md` and `carnet.md`, plus any reference PDFs. Select **RPG → Import adventure…**. See the [user guides](#user-guides) for the pack format and respect each adventure’s license.

</details>

## User guides

**[English guide · PDF](ShaetherLm_V1.7.0_Guide_EN.pdf)** · **[Guide français · PDF](ShaetherLm_V1.7.0_Guide_FR.pdf)** · [Interface screenshots](images/)

Illustrated user guides for ShaetherLm 1.7.0.

## Privacy and control

Local engines run inference on your PC. Hosted models, web searches, cloud vision, dictation and speech services receive the information needed for enabled features. Choose which services to use and when the agent must ask before running a command. Programs launched by the app run with your Windows account’s permissions. [Privacy policy](privacy.md)

ShaetherLm is **proprietary freeware**, free for personal and professional use. Models, engines and external services have separate terms and may have costs.

## Share your experience

How are you using ShaetherLm? What would make it more useful to you? [Join the discussion](https://github.com/sebast242-creator/ShaetherLm/discussions) or [report a bug](https://github.com/sebast242-creator/ShaetherLm/issues).

**ShaetherLm © Sébast242** · [License EN](LICENSE_SHAETHERLM_EN.txt) · [Licence FR](LICENSE_SHAETHERLM_FR.txt) · [Support on Ko-fi](https://ko-fi.com/shaetherlm) · [Contact](mailto:shaetherlm@gmail.com)
