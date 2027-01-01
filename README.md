<div align="center">

# ShaetherLm

**A free, multilingual AI workspace for Windows 10 and 11**

Work with local or cloud models, pick up a project where you left off, or let Aether run a tabletop adventure.

<a href="https://github.com/sebast242-creator/ShaetherLm/releases/download/1.8.0/ShaetherLm.1.8.0.exe"><img src="https://img.shields.io/badge/Download_1.8.0-Portable_EXE-43d9bb?style=for-the-badge&amp;labelColor=13253A" height="38" alt="Download ShaetherLm 1.8.0 portable EXE"></a>&nbsp;&nbsp;<a href="https://apps.microsoft.com/store/detail/9N9F1X8LKFG0?cid=DevShareMCLPCS"><img src="https://get.microsoft.com/images/en-us%20dark.svg" height="38" alt="Get ShaetherLm from the Microsoft Store"></a>

[Release notes & kits](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0) · [User guides](#user-guides)

<a href="images/NEW%20WORKSPACE.1.6.png"><img src="images/NEW%20WORKSPACE.1.6.png" width="700" alt="ShaetherLm workspace with the conversation library and Mood Pulse in Vision mode"></a><br>
<strong>ShaetherLm workspace</strong> · <a href="images/NEW%20WORKSPACE.1.6.png">Enlarge ↗</a>

**[Take the interactive tour ↗](https://sebast242-shaetherlm.static.hf.space/)** · [Agent Desktop](#agent-desktop) · [Features · EN / FR](https://sebast242-shaetherlm.static.hf.space/features.html) · [Compare 8 configurations](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0#user-content-benchmarks)

</div>

## Get started

1. **Open ShaetherLm.** Run the portable EXE from a writable folder, or install the Microsoft Store edition. Store updates follow their own schedule.
2. **Choose your model.** Open **Settings → Connection** and configure a local engine or an online provider. Engines, models and access are set up separately.
3. **Choose your Workspace.** In **Settings → Assistant**, select the folder for your assistant’s files. Save your settings, then chat, attach a document or enable **Agent**.

> Read the notes in my project folder and suggest two ways to organize them. Leave the files untouched.

### Choose where your model runs

Already have a model or API account? Connect it directly. For a first local setup with Strata, [choose a Windows kit](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0#user-content-qwen4-kits).

| Engine or service | What it offers |
| --- | --- |
| **Strata** | Run models locally using GPU memory, system RAM and SSD. |
| **Ollama / BeeLlama** | Connect to a local model server. Ollama also provides cloud models with the appropriate account. |
| **OpenAI / Anthropic / compatible APIs** | Connect to a hosted model or compatible endpoint. OpenAI supports an API key or sign-in with an eligible ChatGPT account. |

Model availability and tool support depend on your chosen backend and model. Online services may require an account, API key or subscription.

<details>
<summary><strong>Optional Windows kits · Agent-Venus, Qwen4 and Muse-Glimmer</strong></summary>

| Kit | What it offers |
| --- | --- |
| [Agent-Venus 35BA3B Q5_K_M Vision](https://github.com/sebast242-creator/Agent-Venus-35BA3B-Q5-K-M-Strata-for-Windows) | Local image analysis and Agent Desktop · **Strata 0.2.49**. [Vision ZIP v1.3](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.8.0/ShaetherLm_Strata_Agent-Venus-35BA3B-Q5_K_M_VISION_Windows_Kit_v1.3.zip) |
| [Qwen4 35B Abliterated Loop](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0#user-content-qwen4-kits) | IQ4_XS v1.5, Q5_K_XL v1.6 or Q6_K_XL v1.5 (**Strata 0.2.49**). [Compare reading and generation speeds](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0#user-content-benchmarks). |
| [Muse-Glimmer 1.5 30B IQ3_S](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.8.0/ShaetherLm_Strata_Muse-Glimmer-1.5-30B-GSQ-RCO-IQ3_S_Windows_Kit_v1.1.zip) | Text-only inference through the compatible API (kit v1.1 · Strata 0.2.47). |

[Downloads, checksums and hardware requirements](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0#user-content-qwen4-kits)

</details>

<details>
<summary><strong>Explore the Strata Console</strong></summary>

### Strata Console

Open **Memory → Engine diagnostics → Console Strata** to follow prompt processing and generation, check the Loop setting, monitor hardware usage and review the last five requests. If Strata disconnects, the console marks the last readings as out of date and retries automatically.

<a href="images/EngineDiagConsole%20ON.png"><img src="images/EngineDiagConsole%20ON.png" width="560" alt="Strata Console showing live prompt reading, Loop T=3 and the five most recent requests, next to Memory"></a>

*[Strata Console · Click to enlarge](images/EngineDiagConsole%20ON.png)*

</details>

## Agent Desktop

Give Aether a window to inspect, then ask it to scroll through a page in Firefox or type into an editor. Choose **View only** or **Control** for each window. Click **Stop** to stop control.

<p align="center">
  <a href="https://sebast242-shaetherlm.static.hf.space/#new"><img src="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/agent-desktop-demo.gif" width="720" alt="Agent Desktop simulation showing precise clicks, drag and drop, scrolling and text entry"></a><br>
  <a href="https://sebast242-shaetherlm.static.hf.space/#new"><strong>Explore the interactive demo on Hugging Face</strong></a><br>
  One real Vénus Lab run · <strong>98.9/100</strong> · 12/12 tasks passed · 0 errors · 0.8 px mean aiming error
</p>

**Agent Desktop requires the [Agent-Venus 35BA3B Q5_K_M Vision kit](https://github.com/sebast242-creator/Agent-Venus-35BA3B-Q5-K-M-Strata-for-Windows) running locally with Strata.** You can use the rest of ShaetherLm with other supported models.

<details>
<summary><strong>Try it in Notepad · Instructions and screenshots</strong></summary>

1. In **Settings → Connection**, select the kit folder and Vision profile. Enable **Read images**, start Strata on port `8200` and wait for **Strata ready**.
2. Open a blank Notepad document. In **Agent → Agent Desktop**, select only Notepad with **Control**, then click **Enable Desktop**. The Agent indicator turns orange.
3. Try the two requests below. Watch the window and click **Stop** to stop Desktop control.

| Try it | Ask your assistant |
|---|---|
| Observe | “Is the Notepad document empty? Don’t click or type.” |
| Act and check | “Type ‘Hello from ShaetherLm’ on one line. Check the result and leave the document open without saving.” |

| Choose what the agent can do | Choose which windows it can use |
|:---:|:---:|
| [![Agent settings](images/agent%20settings.png)](images/agent%20settings.png) | [<img src="images/agent%20desktop.png" width="471" alt="Agent Desktop window picker with View only and Control">](images/agent%20desktop.png) |

**View only** allows observation. **Control** also allows clicks, scrolling and keyboard input. ShaetherLm and its Strata Console stay view only. Screenshots are analyzed locally. Stay at the computer while the agent works. **Stop** cannot undo an action already sent.

</details>

## Work with your assistant

| Try a task | How it works |
| --- | --- |
| **Compare two documents** | Attach the files and ask for a summary. Create a branch from the reply to explore a different interpretation. |
| **Review a project** | Give Agent a workspace, ask it to check the code and follow its progress. Send a clarification or use **STOP** while it works. |
| **Schedule a check** | Use Gong to ask for a build log summary every 30 minutes. |
| **Listen to a reply** | Choose **Read aloud from here**. Vision can replay the expression saved with the reply. |

<details>
<summary><strong>Documents, tools, voice and automation</strong></summary>

- **Chat and collaborate.** Read Markdown, code, tables, LaTeX equations and clickable links. Jump to earlier messages in the conversation library. The compact controls sit beside the message box. Click **Context** above them to jump to the latest message.
- **Delegate with Agent mode.** Give the assistant a goal and let it work through several steps. Send a clarification while it works, or use **STOP** to request an interruption.
- **Work with files and documents.** Search and edit workspace files, read PDFs by page or section, inspect Word and Excel documents, create PDFs and apply targeted patches. Run Python or approved commands through the app’s execution controls.
- **Research on the web.** Choose DuckDuckGo, Brave or Ollama Web. Video transcription depends on the source. A companion utility supports YouTube and Odysee.
- **Speak, listen and show an image.** Use Agent-Venus Vision locally for images, or configure optional online services for image analysis, dictation and speech.
- **Reuse methods and workflows.** Activate skills for a task or connect an optional n8n instance to trigger workflows you authorize.
- **Set a reminder for the agent.** For example, schedule “Check the build log and summarize any errors” every 30 minutes. If the agent is still working at the 30-minute mark, Gong tries again at 60 minutes. Click the amber indicator on **Send** to check the countdown, restart the timer or cancel it.

Large tool outputs are saved in the Workspace while concise excerpts stay in the model’s context. The agent can return to the full output when needed.

[Read the full ShaetherLm feature overview (EN / FR)](https://github.com/sebast242-creator/ShaetherLm/blob/main/Description%20ShaetherLM%20EN%20FR.md)

</details>

<details>
<summary><strong>Sessions, branches and long-term memory</strong></summary>

Open **Sessions** to resume a saved chat. **Checkpoints** capture your progress, and manual or automatic **context cleaning** summarizes earlier exchanges to make room for new work.

### Try another direction

1. Right-click your message or a completed reply and select **Create branch here**. Give the branch a name. It includes the conversation up to that message.
2. Expand the conversation in **Sessions**. Right-click a branch to rename it, change its color or move it to the Workspace trash. Remove any sub-branches first.
3. Choose **From** followed by the parent’s name to return to the original message. From a sub-branch, this takes you up one level.

**Branches share Workspace files and optional long-term memory.** Returning to a parent conversation or deleting a branch leaves file edits and saved memories in place.

At startup, ShaetherLm preselects your last session when available and shows its memory profile (Default, A, B or C). Select **Continue** to resume, or choose another session or a new chat.

Long-term memory is off by default for new profiles. ShaetherLm remembers your choice. You can review proposed memories against their sources, edit or remove entries, and pin useful details.

| Choose a session at startup | Review long-term memory |
| --- | --- |
| [![Startup memory and session picker](images/memory%20at%20startup.png)](images/memory%20at%20startup.png) | [![Long-term memory with sources and editing controls](images/long%20term%20memory.png)](images/long%20term%20memory.png) |

[Memory settings](images/memory.png)

</details>

<details>
<summary><strong>See Agent at work and explore the settings</strong></summary>

![Aether working through a task in Agent mode](images/Aether%20working.png)

[Display](images/Display.png) · [Assistant settings](images/settings%20assistant.png) · [Skills](images/settings%20skills.png) · [Services](images/settings%20services.png) · [n8n](images/settings%20n8n.png)

</details>

## Mood Pulse

Enable Mood Pulse and click the glass while Aether is idle to switch between **Presence, HAL, Iris and Vision**. In Vision, move the pointer across the glass to guide her gaze. Try tapping the glass while she thinks.

[Preview the four modes](https://sebast242-shaetherlm.static.hf.space/#mood-pulse) · [Feature reference in English and French](Description%20ShaetherLM%20EN%20FR.md)

<details>
<summary><strong>Vision 2.1 · Expressions and screenshots</strong></summary>

The mandala contracts into HAL’s lens, and a ring of light reveals Aether in Vision mode.

In **Vision**, Aether breathes gently at rest and while thinking. Move the pointer across the glass to guide her gaze and see the reflections shift. Tap several times while she thinks to see her wink, raise an eyebrow, roll her eyes and briefly close them. These animations run locally without extra calls to the model.

Choose **Read aloud from here** to replay a reply with its expression when the conversation still contains that information.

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

Three knocks sound beneath the village square. What do you do?

Open **RPG** at startup to play *Les Trois Coups de la montagne*, the included French adventure. Aether guides character creation, dice rolls and the story. Save your progress or import your own scenario.

<details>
<summary><strong>Choose an adventure or import a scenario · Français / English</strong></summary>

[![RPG adventure picker with adventures and saved games](images/RPG%20CHOSE%20A%20ADVENTURE.png)](images/RPG%20CHOSE%20A%20ADVENTURE.png)

**Français**

- [Astrenor](https://astrenor.com/fr/telechargements.html) — *L’Académie des aventuriers* pour débuter, ou *Sur la piste de l’artefact* pour une campagne en quatre parties.
- [Le Tombeau de la Fée Mégissière](https://balthazar-rebel.itch.io/tomb-of-the-fey-fellmonger-fr) — un court donjon pour Cairn, avec une carte et des rencontres à négocier.

**English**

- [Trouble in Twin Lakes](https://cairnrpg.com/adventures/first-party/cas-1/) — a Cairn investigation into a string of disappearances.
- [The Haunting](https://www.chaosium.com/cthulhu-quickstart/) — a haunted-house investigation included in the *Call of Cthulhu* Quick-Start Rules.

Prepare a ZIP containing `joueur.md`, `histoire.md`, `regles.md` and `carnet.md`, plus any reference PDFs. Select **RPG → Import adventure…**. See the [user guides](#user-guides) for the pack format and respect each adventure’s license.

</details>

## User guides

**[English guide · PDF](ShaetherLm_V1.8.0_Guide_EN.pdf)** · **[Guide français · PDF](ShaetherLm_V1.8.0_Guide_FR.pdf)** · [Interface screenshots](images/)

The illustrated guides are also built into the app. See pages 10–11 for Agent Desktop.

## Privacy and control

Local engines run inference on your PC. Hosted models, web searches, cloud vision, dictation and speech services receive the information needed for enabled features. Choose which services to use and when the agent must ask before running a command. Programs launched by the app run with your Windows account’s permissions. [Privacy policy](privacy.md)

ShaetherLm is **proprietary freeware**, free for personal and professional use. Models, engines and external services have separate terms and may have costs.

## Share your experience

How are you using ShaetherLm? What would make it more useful to you? [Join the discussion](https://github.com/sebast242-creator/ShaetherLm/discussions) or [report a bug](https://github.com/sebast242-creator/ShaetherLm/issues).

**ShaetherLm © Sébast242** · [License EN](LICENSE_SHAETHERLM_EN.txt) · [Licence FR](LICENSE_SHAETHERLM_FR.txt) · [Support on Ko-fi](https://ko-fi.com/shaetherlm) · [Contact](mailto:shaetherlm@gmail.com)
