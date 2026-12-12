<div align="center">

# ShaetherLm

**Your AI workspace for Windows · Work, create, play**

Chat with a local or cloud model, give an agent a task, and pick up where you left off. Documents, web research, voice and memory come together in one free, multilingual desktop app.

**[Download 1.4.3 · Portable EXE ↓](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4.3/ShaetherLm.1.4.3.exe)** · **[Microsoft Store](https://apps.microsoft.com/store/detail/9N9F1X8LKFG0?cid=DevShareMCLPCS)** · [All releases](https://github.com/sebast242-creator/ShaetherLm/releases/latest) · [User guides](#user-guides)

</div>

[![ShaetherLm workspace with message capsules, Mood Pulse in Vision mode and the conversation library](images/End%20work%20all%20open.png)](images/End%20work%20all%20open.png)

## What’s new in 1.4.3

- **A clearer conversation.** Rounded message capsules with cyan accents for Aether and amber accents for you.
- **Easier reading.** Softer gray-blue text, more subtle bold and bold italic, and clear, clickable links.
- **Attachments you control.** Review and remove documents, images and WAV audio before sending.
- **Cleaner tables and math.** Short table columns stay readable alongside longer descriptions. Math renders in the chat and in table cells.

## Get started

1. **Get the app.** Download the portable Windows EXE or install ShaetherLm from the Microsoft Store. Store updates follow their own release schedule.
2. **Choose your model.** Open **Settings → Connection** and configure a local engine or an online provider. Engines, models and access are set up separately.
3. **Choose your Workspace.** In **Settings → Assistant**, select the folder for your assistant’s files. Save your settings, then chat, attach a document or enable **Agent**.

**Try it:** “Read the documents in my project folder, summarize the open questions, then save a shortlist of next steps.”

### Choose where your model runs

| Engine or service | What it offers |
| --- | --- |
| **Strata** | Local inference using GPU memory, system RAM and SSD, with ready-to-use Qwen4 Windows kits below. |
| **Ollama / BeeLlama** | Connect to a local model server. Ollama also provides cloud models with the appropriate account. |
| **OpenAI / Anthropic / compatible APIs** | Connect to a hosted model or compatible endpoint. OpenAI supports an API key or sign-in with an eligible ChatGPT account. |

Model availability and tool support depend on your chosen backend and model. Online services may require an account, API key or subscription.

## Qwen4 35B · Three Windows kits for Strata

Extract your chosen kit and run **`INSTALL.cmd`**. The installer prepares Strata, downloads the required weights and creates a connection profile. It can reuse compatible original GGUF files you already downloaded.

| Kit v1.0 | Configuration | Download |
| --- | --- | --- |
| **IQ4_XS Loop · Standard** | Standard weights with three-pass reasoning | [Windows ZIP](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4.3/ShaetherLm_Strata_Qwen4_35B_IQ4_XS_Loop_Windows_Kit_v1.0.zip) · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4.3/ShaetherLm_Strata_Qwen4_35B_IQ4_XS_Loop_Windows_Kit_v1.0.zip.sha256) |
| **IQ4_XS Loop · Abliterated** | SC117’s modified weights with three-pass reasoning | [Windows ZIP](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4.3/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-IQ4_XS_LOOPED_Windows_Kit_v1.0.zip) · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4.3/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-IQ4_XS_LOOPED_Windows_Kit_v1.0.zip.sha) |
| **Q5_K_XL · Standard mode** | Higher-bit quantization without Loop | [Windows ZIP](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4.3/ShaetherLm_Strata_Qwen4_35B_Q5_Windows_Kit_v1.0.zip) · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4.3/ShaetherLm_Strata_Qwen4_35B_Q5_Windows_Kit_v1.0.zip.sha256) |

**Reference PC:** RTX 5070 Ti · **16 GB VRAM · 32 GB RAM · SSD**. The maintainer’s current context setting is **133K**. Capacity and performance depend on the kit, hardware and settings.

### IQ4_XS Loop · Standard and Abliterated

[![Qwen4 IQ4_XS Loop standard on the left and SC117 Abliterated Loop on the right, shown in separate local sessions](images/Qwen4-IQ4-XS-Loop-Standard-vs-Abliterated.png)](images/Qwen4-IQ4-XS-Loop-Standard-vs-Abliterated.png)

Left: standard IQ4_XS Loop. Right: SC117’s abliterated variant, with weights modified to reduce refusal behaviour. Both run locally with three-pass reasoning and a 133K context window, averaging around 60 tokens per second in local use. These are separate sessions, not a controlled performance comparison.

<details>
<summary><strong>Setup, runtime versions and the Q5 reference screenshot</strong></summary>

Use **64-bit Windows**, an NVIDIA driver compatible with **CUDA 13**, and an SSD. Allow about **60 GB** of free SSD space for IQ4_XS Loop, **65 GB** for Abliterated Loop or **80 GB** for Q5_K_XL installation. The kits download the model weights separately.

In **Settings → Connection → Strata**, select the installed kit folder and its generated profile, then click **Start Strata**. Alternatively, use **`START-OPTIONS.cmd`** to configure context, token budgets, memory reserves and available Loop options before launch. Use **`START.cmd`** for the original profile. Use one launch method per server at a time.

[See the Strata connection settings](https://huggingface.co/spaces/sebast242/ShaetherLm/blob/main/settings%20connection%20start%20strata.png)

With reasoning disabled, the Loop kits use a single pass. Standard Loop and Q5 use **Strata Terminal 0.2.28 / CUDA engine 0.1.74**; Abliterated Loop uses **Strata 0.2.29 / CUDA engine 0.1.77**, with MTP drafting enabled.

**Keep requested response budget** is enabled by default for new Strata profiles in ShaetherLm. If the requested budget exceeds the remaining context, the request can be rejected; disabling it lets the budget be shortened to fit.

[Standard Loop and Q5 instructions](https://github.com/sebast242-creator/Qwen4-35B-IQ4-LOOP-Q5-Strata-Kits-for-Windows) · [Abliterated Loop instructions](https://github.com/sebast242-creator/Qwen4-35B-A3B-Abliterated-UD-IQ4_XS-for-Strata-on-Windows) · [Abliterated model card](https://huggingface.co/sebast242/LOOPED-ABLITERATED-QWEN4-35B-SC117-IQ4-XS-STRATA)

![Strata console running Qwen4 35B Q5_K_XL in standard mode](images/Qwen4-35B-A3B_Q5_K_XL_Strata%20.png)

</details>

## Work with your assistant

- **Chat and collaborate.** Read Markdown, code, tables, LaTeX equations and clickable links. Jump to earlier messages in the conversation library.
- **Delegate with Agent mode.** Give the assistant a goal and let it work through several steps. Send a clarification while it works, or use **STOP** to request an interruption.
- **Work with files and documents.** Search and edit workspace files, read PDFs by page or section, inspect Word and Excel documents, create PDFs and apply targeted patches. Run Python or approved commands through the app’s execution controls.
- **Research on the web.** Choose DuckDuckGo, Brave or Ollama Web. Video transcription depends on the source; a companion utility supports YouTube and Odysee.
- **Speak, listen and show an image.** Use Groq Whisper for dictation, compatible Groq vision models for image analysis and Microsoft Edge TTS for speech. Follow the text, pause and resume playback.
- **Reuse methods and workflows.** Activate skills for a task or connect an optional n8n instance to trigger workflows you authorize.

Large tool outputs are saved in the Workspace while concise excerpts stay in the model’s context. The agent can return to the full output when needed.

[Read the full ShaetherLm feature overview (EN / FR)](https://github.com/sebast242-creator/ShaetherLm/blob/main/Description%20ShaetherLM%20EN%20FR.md)

<details>
<summary><strong>See Agent at work and explore the settings</strong></summary>

![Aether working through a task in Agent mode](images/Aether%20working.png)

[Assistant settings](images/settings%20assistant.png) · [Skills](images/settings%20skills.png) · [Services](images/settings%20services.png) · [n8n](images/settings%20n8n.png)

</details>

## Pick up where you left off

The **Session library** lets you open a saved chat or start a new one. **Checkpoints** capture where work stands so you can resume a project later. Manual or automatic **context cleaning** summarizes earlier exchanges when you need more room.

Optional **long-term memory** is managed separately: review proposed memories against their sources, edit or remove entries, and pin useful details. Your files, saved sessions and memories are organized in your selected Workspace.

<details>
<summary><strong>Session and memory screenshots</strong></summary>

| Choose a session at startup | Review long-term memory |
| --- | --- |
| [![Startup memory and session picker](images/memory%20at%20startup.png)](images/memory%20at%20startup.png) | [![Long-term memory with sources and editing controls](images/long%20term%20memory.png)](images/long%20term%20memory.png) |

[Memory settings](images/settings%20memory.png)

</details>

## Mood Pulse · Mandala, HAL and Vision

Mood Pulse accompanies the tone expressed by the assistant. Enable it and click the glass porthole while the assistant is idle to cycle through **Mandala → HAL → Vision**.

In **Vision**, Aether blinks, tilts her head and moves her lips with voice playback. Stars orbit a shifting halo, with brief expressions as she speaks.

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

**[English guide · PDF](ShaetherLm_V1.4_Guide_EN.pdf)** · **[Guide français · PDF](ShaetherLm_V1.4_Guide_FR.pdf)** · [Interface screenshots](images/)

The illustrated version 1.4 guides are also available from **Settings → User guide (EN / FR)**.

## Privacy and control

Local engines run inference on your PC. Hosted models, web searches, cloud vision, dictation and speech services receive the information needed for enabled features. Choose which services to use and when the agent must ask before running a command. Programs launched by the app run with your Windows account’s permissions. [Privacy policy](privacy.md)

ShaetherLm is **proprietary freeware**, free for personal and professional use. Models, engines and external services have separate terms and may have costs.

## Share your experience

How are you using ShaetherLm? What would make it more useful to you? [Join the discussion](https://github.com/sebast242-creator/ShaetherLm/discussions) or [report a bug](https://github.com/sebast242-creator/ShaetherLm/issues).

**ShaetherLm © Sébast242** · [License EN](LICENSE_SHAETHERLM_EN.txt) · [Licence FR](LICENSE_SHAETHERLM_FR.txt) · [Support on Ko-fi](https://ko-fi.com/shaetherlm) · [Contact](mailto:shaetherlm@gmail.com)
