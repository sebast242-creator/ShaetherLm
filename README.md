# ShaetherLm

**A free, multilingual AI workspace for Windows.** Work, create, play... with a model running on your PC, give an agent a task in your project folder, and pick up where you left off later. ShaetherLm brings together documents, web research, voice, tools, and memory in one desktop application.

**[Download the portable Windows app](https://github.com/sebast242-creator/ShaetherLm/releases/latest)** · **[Get it from Microsoft Store](https://apps.microsoft.com/store/detail/9N9F1X8LKFG0?cid=DevShareMCLPCS)** · [Quick start](#quick-start) · [User guides](#user-guides)

[![ShaetherLm desktop showing the chat, agent controls, Mood Pulse, and conversation library](images/End%20work%20all%20open.png)](images/End%20work%20all%20open.png)

## What's new in 1.4.3

- **Refined chat layout.** Rounded message capsules with cyan accents for Aether and amber accents for you.
- **Clearer text formatting.** Stronger bold and corrected bold-italic rendering, with softer white text.
- **Removable attachments.** Review and remove documents, images, and WAV files before sending.
- **Easier server selection.** The Strata folder picker opens one level above the previously selected server.

[![ShaetherLm workspace with Vision mode active in the Mood Pulse porthole](images/workspace%20moodpulse%20vision%20mode.png)](images/workspace%20moodpulse%20vision%20mode.png)

## Choose where your model runs

| Engine or service | Use it to |
| --- | --- |
| **Strata** | Run Qwen4 35B locally across VRAM, system RAM, and SSD. |
| **Ollama** | Use locally installed models or access Ollama Cloud with the appropriate account. |
| **OpenAI, Anthropic, and compatible APIs** | Connect to a hosted model or a compatible local endpoint. OpenAI supports an API key or sign-in with an eligible ChatGPT account. |

Change the engine or model from **Settings**. Checkpoints let you carry the useful context of a project into a later session. Model availability and tool support depend on the engine and model you choose.

## Qwen4 35B on Windows with Strata

Choose **IQ4_XS Loop**, **IQ4_XS Abliterated Loop**, or **Q5_K_XL** in standard mode. Extract the chosen Windows kit, run **INSTALL.cmd**, then select its folder and generated profile in **Settings → Connection → Strata**. The installer can reuse GGUF files you already downloaded.

The kits include a launcher for choosing context, token budgets, and memory settings before the server starts. In ShaetherLm, **Keep requested response budget** is enabled by default for new Strata profiles.

The IQ4_XS Loop and Q5_K_XL reference configurations were tested on an RTX 5070 Ti with 16 GB of VRAM, 32 GB of system RAM, and an SSD, with a **119K context window**.

### IQ4_XS Abliterated Loop · 3 passes

The SC117 abliterated UD-IQ4_XS variant uses **Strata 0.2.29**, the Loop adapter, and MTP drafting. See the [model page](https://huggingface.co/sebast242/LOOPED-ABLITERATED-QWEN4-35B-SC117-IQ4-XS-STRATA) for its configuration and setup instructions.

[Download the Windows kit](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.4.2/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-IQ4_XS_LOOPED_Windows_Kit_v1.0.zip) · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.4.2/ShaetherLm_Strata_Qwen4-35B-A3B-abliterated-UD-IQ4_XS_LOOPED_Windows_Kit_v1.0.zip.sha)

### IQ4_XS Loop · 3 passes

Strata loaded the Loop adapter at three passes. In one completed request, it processed a 57,022-token prompt and generated 1,387 tokens at 65.7 tok/s.

[Download the Windows kit](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.4.2/ShaetherLm_Strata_Qwen4_35B_IQ4_XS_Loop_Windows_Kit_v1.0.zip) · [SHA‑256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.4.2/ShaetherLm_Strata_Qwen4_35B_IQ4_XS_Loop_Windows_Kit_v1.0.zip.sha256)

![Strata console running Qwen4 35B IQ4_XS Loop](images/Qwen4-35B-A3B-IQ4_XS_Strata%20LOOPED%20.png)

### Q5_K_XL · Standard mode

The Q5 kit runs in standard mode. Generation ranged from 56 to 82 tok/s across several requests in the reference session.

[Download the Windows kit](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.4.2/ShaetherLm_Strata_Qwen4_35B_Q5_Windows_Kit_v1.0.zip) · [SHA‑256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.4.2/ShaetherLm_Strata_Qwen4_35B_Q5_Windows_Kit_v1.0.zip.sha256)

![Strata console running Qwen4 35B Q5_K_XL](images/Qwen4-35B-A3B_Q5_K_XL_Strata%20.png)

## Give your assistant something to do

- **Chat and collaborate.** Read Markdown, code blocks, tables, LaTeX equations, and clickable links. Jump to earlier messages in the conversation library.
- **Delegate with Agent mode.** Give the assistant a goal and let it work through several steps. Send a clarification while it works, or use **STOP** to request an interruption.
- **Use 17 built-in tools.** Search and edit workspace files, calculate, create PDFs, and apply targeted patches. The agent can run Python or launch a program through the app’s execution controls. Open supported files and previews directly from the chat.
- **Work with documents and the web.** Read TXT and PDF files by page or section, inspect DOCX and XLSX files, and search with DuckDuckGo, Brave, or Ollama Web. Video transcripts depend on the source. A companion transcription utility can handle YouTube and Odysee.
- **Speak, listen, and show an image.** Dictate with Groq Whisper, analyze images with a compatible Groq vision model, or listen to replies with Microsoft Edge TTS. Follow the text, pause, and resume playback.
- **Reuse a method or automate a workflow.** Activate skills for the task at hand. Connect an optional n8n instance to let the agent trigger the workflows you authorize.

**Try it:** “Read the documents in my project folder, summarize the open questions, then save a shortlist of next steps.”

<details>
<summary>See the agent at work and configure its services</summary>

![Aether working through a task in Agent mode](images/Aether%20working.png)

[Assistant settings](images/settings%20assistant.png) · [Skills](images/settings%20skills.png) · [Services](images/settings%20services.png) · [n8n](images/settings%20n8n.png)

</details>

- **More room in context for long agent tasks.** ShaetherLm saves large tool outputs in your workspace and keeps concise excerpts in the model’s context. The agent can read the full output again when it needs the details.

## Pick up where you left off

**Session library** lets you open a saved chat or start a new conversation from the sidebar. **Checkpoints** capture the state of your work so you can select the session you want to resume at startup. When a conversation fills the model’s context, manual or automatic **context cleaning** can summarize earlier exchanges for the next stage.

**Long-term memory** is optional and managed separately. Review proposed memories against their sources, edit or remove entries, and pin important details for later conversations. Your files, saved sessions, and memories are organized in the Workspace you select.

| Choose a session at startup | Review long-term memory |
| --- | --- |
| [![Memory at Startup with the selected engine, model, and session](images/memory%20at%20startup.png)](images/memory%20at%20startup.png) | [![Long-term memory with saved entries, sources, and editing controls](images/long%20term%20memory.png)](images/long%20term%20memory.png) |

[Memory settings](images/settings%20memory.png)

## Mood Pulse and RPG

**Mood Pulse** responds to the tone the assistant expresses. While the assistant is idle, click the glass porthole to cycle through **Mandala** (animated patterns), **HAL** (the red lens and its voice lines), and **Vision** (an expressive portrait with an animated halo).

In **Vision**, Aether’s portrait blinks, tilts her head, and moves her lips with voice playback. Stars orbit a shifting halo, and brief expressions can return during longer spoken replies.

<table>
  <tr>
    <td align="center"><a href="images/moodpulse%20wonder%20joy---%20playfull.png"><img src="images/moodpulse%20wonder%20joy---%20playfull.png" width="135" alt="Mood Pulse mandala showing a playful expression"></a><br>Playful</td>
    <td align="center"><a href="images/moodpulse%20mode%20HAL.png"><img src="images/moodpulse%20mode%20HAL.png" width="135" alt="HAL-style red light in the Mood Pulse porthole"></a><br>HAL</td>
    <td align="center"><a href="images/moodpulse%20vision.png"><img src="images/moodpulse%20vision.png" width="135" alt="Aether’s animated portrait in the Vision mode of Mood Pulse"></a><br>Vision</td>
    <td align="center"><a href="images/mood%20pulse%20-%20joie%20tendresse%20attentive.png"><img src="images/mood%20pulse%20-%20joie%20tendresse%20attentive.png" width="135" alt="Mood Pulse mandala expressing joy, tenderness, and attentiveness"></a><br>Attentive</td>
    <td align="center"><a href="images/moodpulse%20thinking2.png"><img src="images/moodpulse%20thinking2.png" width="135" alt="Mood Pulse mandala while the assistant is thinking"></a><br>Thinking</td>
  </tr>
</table>

**RPG mode** turns the assistant into a game master. Create a character, roll dice, and return to a saved game. The included French-language adventure, **Les Trois Coups de la montagne**, is available when you first open RPG mode. You can also import other adventures as ZIP files.

[![RPG adventure picker with parchment styling, adventure list, and a saved game](images/RPG%20CHOSE%20A%20ADVENTURE.png)](images/RPG%20CHOSE%20A%20ADVENTURE.png)

### Free tabletop adventures to adapt

These sites offer free scenarios and game materials. To use one in ShaetherLm, prepare a ZIP containing `joueur.md`, `histoire.md`, `regles.md`, and `carnet.md`. Add any reference PDFs to the same ZIP, then choose **RPG → Import adventure…**. See the [user guides](#user-guides) for the pack format.

**Français**

- [Astrenor — Téléchargements gratuits](https://astrenor.com/fr/telechargements.html) — *L’Académie des aventuriers* pour une initiation, ou *Sur la piste de l’artefact* pour une campagne en quatre parties. Règles et personnages prétirés disponibles sur la même page.
- [Le Tombeau de la Fée Mégissière](https://balthazar-rebel.itch.io/tomb-of-the-fey-fellmonger-fr) — Un court donjon pour Cairn, avec une carte, des créatures et des rencontres à négocier.

**English**

- [Trouble in Twin Lakes](https://cairnrpg.com/adventures/first-party/cas-1/) — Investigate a string of disappearances in this Cairn Second Edition adventure.
- [The Haunting — Call of Cthulhu Quick-Start](https://www.chaosium.com/cthulhu-quickstart/) — A classic haunted-house investigation with starter rules and ready-to-play investigators.

## Quick start

1. Download **ShaetherLm.exe** from [GitHub Releases](https://github.com/sebast242-creator/ShaetherLm/releases/latest), or use the [Microsoft Store](https://apps.microsoft.com/store/detail/9N9F1X8LKFG0?cid=DevShareMCLPCS).
2. Open **Settings → Connection** and select your engine or provider. Prepare your local model or enter the credentials the provider requires.
3. In **Settings → Assistant**, choose your Workspace. Save the settings, then send a message, attach a file, or turn on **Agent** and give it a task.

## User guides

Open **User guide (EN)** or **User guide (FR)** from **Settings** for illustrated instructions. [Browse the interface screenshots](images/)

## Privacy and permissions

Local engines run inference on your machine. When you use hosted models or services such as web search, cloud vision, dictation, or speech synthesis, those services receive the data needed for the feature. Choose which services to enable and when the agent must ask before running a command. Programs started by the app run with the permissions of your Windows account. [Privacy policy](privacy.md)

**ShaetherLm © Sébast242** · [Freeware license in English](LICENSE_SHAETHERLM_EN.txt) · [Licence originale en français](LICENSE_SHAETHERLM_FR.txt) · [Support the project on Ko-fi](https://ko-fi.com/shaetherlm) · [Contact](mailto:shaetherlm@gmail.com)
