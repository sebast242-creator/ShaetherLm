<div align="center">

# ShaetherLm

**Your AI workspace for Windows · Work, create, play**

Chat with a local or cloud model, give an agent a task, and pick up where you left off. Documents, web research, voice and memory come together in one free, multilingual desktop app.

**[Download 1.6.3 · Portable EXE ↓](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.6.3/ShaetherLm.1.6.3.exe)** · **[Microsoft Store](https://apps.microsoft.com/store/detail/9N9F1X8LKFG0?cid=DevShareMCLPCS)** · [Release notes](https://github.com/sebast242-creator/ShaetherLm/releases/latest) · [User guides](#user-guides)

</div>

[![ShaetherLm workspace with message capsules, Mood Pulse in Vision mode and the conversation library](images/NEW%20WORKSPACE.1.6.png)](images/NEW%20WORKSPACE.1.6.png)

## What's new in 1.6.3

- **Faster session switching** — Optimized conversation loading and saving, especially for long sessions.
- **New `/stop_run_command` command** — Interrupt a running command (for example, to stop a Godot test run) without stopping the agent's task. Automatic reminders appear every five minutes.
- **General performance improvements** — A smoother, more responsive experience.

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

These kits are separate from the ShaetherLm app. Choose **UD-IQ4_XS** for lower memory use or **UD-Q5_K_XL** and **UD-Q6_K_XL** for higher quantization precision. The IQ4 and Q5 v1.2 kits use [Strata 0.2.37](https://github.com/Niko1221/Strata/releases/tag/v0.2.37) with **Control 0.1.89** and the **q4-lite CUDA 13 engine 0.1.89**.

### IQ4_XS · Lighter on memory

This kit runs **SC117 Qwen4-35B-A3B UD-IQ4_XS** locally. Default with reasoning enabled: **Loop ×3**.

**[Download IQ4 kit v1.2](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.6.3/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-IQ4_XS_LOOPED_Windows_Kit_v1.2.zip)** · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.6.3/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-IQ4_XS_LOOPED_Windows_Kit_v1.2.zip.sha) · [Kit guide](https://github.com/sebast242-creator/Qwen4-35B-A3B-Abliterated-UD-IQ4_XS-for-Strata-on-Windows) · [Model card](https://huggingface.co/sebast242/LOOPED-ABLITERATED-QWEN4-35B-SC117-IQ4-XS-STRATA)

<a href="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/Qwen4%20iq4%20xs%20abliterated%20loop%20console.png"><img src="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/Qwen4%20iq4%20xs%20abliterated%20loop%20console.png" width="360" alt="Strata console running the Qwen4 35B Abliterated Loop kit"></a>

### Install and launch

1. Extract the ZIP to an SSD and run `INSTALL.cmd`. You need **64-bit Windows**, a **CUDA 13-compatible NVIDIA driver** and about **65 GB** free for a fresh install. The installer downloads about **32 GB** of model weights or reuses the original GGUF shards with `-GGUFDirectory`.
2. In ShaetherLm, open **Settings → Connection → Strata**, select the installed kit folder and its generated JSON profile, then click **Start Strata**. Alternatively, run `START.cmd` from the kit folder. Use one launch method at a time.

**Local API:** `http://127.0.0.1:8194/v1`  
**Model ID:** `qwen4-35b-a3b-aether-abliterated-ud-iq4_xs`

### Q5_K_XL · Higher precision

**[Download Q5 kit v1.2](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.6.3/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-Q5_K_XL_LOOPED_Windows_Kit_v1.2.zip)** · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.6.3/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-Q5_K_XL_LOOPED_Windows_Kit_v1.2.zip.sha) · [Q5 kit guide](https://github.com/sebast242-creator/Qwen4-35B-Abliterated-Q5-Loop-Strata-for-Windows)

Default with reasoning enabled: **Loop ×2**. Allow at least **75 GB** of free SSD space. Use the Q5 guide for setup and connection; the IQ4 settings above are specific to that kit.

### Q6_K_XL · Highest precision of the three

**[Download Q6 kit v1.2](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.6.3/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-Q6_K_XL_LOOPED_Windows_Kit_v1.2.zip)** · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.6.3/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-Q6_K_XL_LOOPED_Windows_Kit_v1.2.zip.sha)

## Qwen4 35B A3B Abliterated on a 16 GB RTX 5070 Ti

Windows · RTX 5070 Ti (16 GB) · 32 GB RAM · Strata engine 0.1.89 · 134,144-token context window

**IQ4_XS at ×1** led the seven runs at **935 tok/s** for prompt reading and **150.2 tok/s** for generation. IQ4_XS at ×3 and UD-Q6_K_XL at ×1 both generated about 58 tokens per second, but IQ4_XS read new prompts about 41% faster.

Select any console screenshot to open it at full size.

| Quantization | Passes | Read (tok/s) | Generate (tok/s) | RAM (GiB) | Strata Console |
|:---|:---:|---:|---:|---:|:---:|
| **IQ4_XS** | ×1 | 935 | 150.2 | 20.8 | [<img src="./benchmarks/qwen4-35b/iq4-xs-x1.png" width="136" alt="Enlarge IQ4_XS ×1 console">](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/benchmarks/qwen4-35b/iq4-xs-x1.png) |
| **IQ4_XS** | ×2 | 529 | 82.4 | 21.8 | [<img src="./benchmarks/qwen4-35b/iq4-xs-x2.png" width="136" alt="Enlarge IQ4_XS ×2 console">](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/benchmarks/qwen4-35b/iq4-xs-x2.png) |
| **IQ4_XS** | ×3 | 371 | 58.1 | 22.7 | [<img src="./benchmarks/qwen4-35b/iq4-xs-x3.png" width="136" alt="Enlarge IQ4_XS ×3 console">](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/benchmarks/qwen4-35b/iq4-xs-x3.png) |
| **UD-Q5_K_XL** | ×1 | 327 | 86.7 | 26.4 | [<img src="./benchmarks/qwen4-35b/ud-q5-k-xl-x1.png" width="136" alt="Enlarge UD-Q5_K_XL ×1 console">](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/benchmarks/qwen4-35b/ud-q5-k-xl-x1.png) |
| **UD-Q5_K_XL** | ×2 | 183 | 50.9 | 25.8 | [<img src="./benchmarks/qwen4-35b/ud-q5-k-xl-x2.png" width="136" alt="Enlarge UD-Q5_K_XL ×2 console">](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/benchmarks/qwen4-35b/ud-q5-k-xl-x2.png) |
| **UD-Q6_K_XL** | ×1 | 263 | 58.7 | 26.9 | [<img src="./benchmarks/qwen4-35b/ud-q6-k-xl-x1.png" width="136" alt="Enlarge UD-Q6_K_XL ×1 console">](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/benchmarks/qwen4-35b/ud-q6-k-xl-x1.png) |
| **UD-Q6_K_XL** | ×2 | 157 | 43.8 | 28.8 | [<img src="./benchmarks/qwen4-35b/ud-q6-k-xl-x2.png" width="136" alt="Enlarge UD-Q6_K_XL ×2 console">](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/benchmarks/qwen4-35b/ud-q6-k-xl-x2.png) |

**How to read the results**

Each row covers the five completed requests shown in its screenshot. For each phase, we divided total tokens by total time in the Strata logs. Reading excludes tokens reused from cache. The console’s “Run avg.” can cover a different set of requests. RAM shows total system usage at capture time.

×1 runs without Loop. ×2 and ×3 use two and three passes. Prompt lengths and cache reuse varied across sessions. These results measure speed, not answer quality.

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

In **Ask** mode, long-term memory starts unchecked for a new profile. ShaetherLm remembers your confirmed choice. You can review proposed memories against their sources, edit or remove entries, and pin useful details.

<details>
<summary><strong>Session and memory screenshots</strong></summary>

| Choose a session at startup | Review long-term memory |
| --- | --- |
| [![Startup memory and session picker](images/memory%20at%20startup.png)](images/memory%20at%20startup.png) | [![Long-term memory with sources and editing controls](images/long%20term%20memory.png)](images/long%20term%20memory.png) |

[Memory settings](images/settings%20memory.png)

</details>

## Mood Pulse · Mandala, HAL and Vision

Mood Pulse accompanies the tone expressed by the assistant. Enable it and click the glass porthole while the assistant is idle to cycle through **Mandala → HAL → Vision**.

The mandala contracts into HAL’s lens. On the next click, a ring of light reveals Aether. When you return to Mandala, she closes her eyes briefly before the pattern reappears.

In **Vision**, Aether breathes gently at rest and while thinking. Move the pointer across the glass to guide her gaze and see the reflections shift. Tap several times while she thinks to see her wink, raise an eyebrow, roll her eyes and briefly close them. These animations run locally without extra calls to the model.

Choose **Read aloud from here** to replay a reply with its expression when the conversation still contains that information.

<table>
<tr>
<td align="center"><a href="images/moodpulse%20thinking.png"><img src="images/moodpulse%20thinking.png" width="155" alt="Mood Pulse animated mandala"></a><br><strong>Mandala</strong></td>
<td align="center"><a href="images/HAL%20MOOD.png"><img src="images/HAL%20MOOD.png" width="155" alt="Mood Pulse in HAL mode"></a><br><strong>HAL</strong></td>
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

[![ShaetherLm workspace with Vision active](images/workspace%20moodpulse%20vision%20mode.png)](images/workspace%20moodpulse%20vision%20mode.png)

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

**[English guide · PDF](ShaetherLm_V1.6.3_Guide_EN.pdf)** · **[Guide français · PDF](ShaetherLm_V1.6.3_Guide_FR.pdf)** · [Interface screenshots](images/)

Illustrated user guides for ShaetherLm 1.6.3.

## Privacy and control

Local engines run inference on your PC. Hosted models, web searches, cloud vision, dictation and speech services receive the information needed for enabled features. Choose which services to use and when the agent must ask before running a command. Programs launched by the app run with your Windows account’s permissions. [Privacy policy](privacy.md)

ShaetherLm is **proprietary freeware**, free for personal and professional use. Models, engines and external services have separate terms and may have costs.

## Share your experience

How are you using ShaetherLm? What would make it more useful to you? [Join the discussion](https://github.com/sebast242-creator/ShaetherLm/discussions) or [report a bug](https://github.com/sebast242-creator/ShaetherLm/issues).

**ShaetherLm © Sébast242** · [License EN](LICENSE_SHAETHERLM_EN.txt) · [Licence FR](LICENSE_SHAETHERLM_FR.txt) · [Support on Ko-fi](https://ko-fi.com/shaetherlm) · [Contact](mailto:shaetherlm@gmail.com)
