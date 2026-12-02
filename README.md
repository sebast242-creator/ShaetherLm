# ShaetherLm

**A free, multilingual AI workspace for Windows.** Work, create, play... with a model running on your PC, give an agent a task in your project folder, and pick up where you left off later. ShaetherLm brings together documents, web research, voice, tools, and memory in one desktop application.

**[Download the portable Windows app](https://github.com/sebast242-creator/ShaetherLm/releases/latest)** · **[Get it from Microsoft Store](https://apps.microsoft.com/store/detail/9N9F1X8LKFG0?cid=DevShareMCLPCS)** · [Quick start](#quick-start) · [User guides](#user-guides)

[![ShaetherLm desktop showing the chat, agent controls, Mood Pulse, and conversation library](images/End%20work%20all%20open.png)](images/End%20work%20all%20open.png)

## What's new in 1.4

- Open **Session library** in the sidebar to switch between saved chat sessions or start a new conversation.
- Choose one, two, or three passes with **Loop passes** in Strata when you select a Looped profile.
- Follow and Pause use the same dark steel finish as the toolbar. Continue and Settings use the same finish on the startup screen.

## Choose where your model runs

| Engine or service | Use it to |
| --- | --- |
| **Strata - Strata Loop** | Run compatible models locally across VRAM, system RAM, and SSD. Add the Strata Looped kit to try the Looped adapter with Gyro-S 125B. |
| **Ollama** | Use locally installed models or access Ollama Cloud with the appropriate account. |
| **BeeLlama** | Run a compatible local GGUF model with a configurable context window. |
| **Qwen Loop** | Run Qwen3.8 27b with a Looped Qwen adapter on Windows through NInfer. |
| **OpenAI, Anthropic, and compatible APIs** | Connect to a hosted model. OpenAI supports an API key or sign-in with an eligible ChatGPT account. |

Change the engine or model from **Settings**. Checkpoints let you carry the useful context of a project into a later session. Model availability and tool support depend on the engine and model you choose.

### Qwen Loop on Windows

Run **Qwen3.8-27B IQ4_XS** with the Looped Qwen adapter through **NInfer**. Open **Settings → Connection → Qwen Loop** and choose the prepared server folder. The reference setup uses **80K context, 14K maximum response, 3 passes and XHigh reasoning** on an RTX 5070 Ti with **16 GB of VRAM**. The model and engine are separate downloads. [Qwen Loop installation and downloads](https://huggingface.co/sebast242/Qwen3.8-27B-i1-IQ4_XS-LOOP)

### Run a large model locally

The Strata reference setup runs the **Gyro-S quantization of Qwen3.8-Flash-Next 125B MoE** on an **RTX 5070 Ti with 16 GB of VRAM, 32 GB of RAM, and an SSD**. The model runs across those resources. Available context and generation speed depend on your hardware and settings.

The optional **Strata + Gyro-S kit** downloads and prepares the engine and model. Point ShaetherLm to the prepared folder, click **Start Strata** in **Settings → Connection**, and wait for the ready indicator. A **BeeLlama + Qwen3.8-27B kit** is also available. [Strata and BeeLlama kits in the v1.4 release](https://github.com/sebast242-creator/ShaetherLm/releases/tag/v1.4#assets)

<details>
<summary>See the Strata setup and monitor</summary>

![Start Strata and its engine options in Connection settings](images/settings%20connection%20start%20strata.png)

![Strata monitor on an RTX 5070 Ti with 16 GB of VRAM](images/Strata%20overview%20with%205070ti.png)

[Model settings](images/settings%20model.png) · [Engine diagnostics](images/engine%20diag.png)

</details>

### Strata Looped · Qwen3.8-Flash-Next 125B Gyro-S

The optional **Strata Looped kit** reuses your existing Gyro-S weights. It installs a Windows build of the Strata fork and downloads the Looped adapter and the required NVIDIA libraries. [Download the Strata Looped kit](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Strata_Looped_Kit_v1.0.zip) · [Looped adapter by alesha-pro](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next)

1. Install the **Strata + Gyro-S** base kit first if you need it. Extract the Looped kit and run **INSTALL.cmd**, then select your existing Gyro-S folder. [Download the Gyro-S base kit](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Strata_Kit_v1.3_0.2.23.zip)
2. In **Settings → Connection → Strata**, choose the new Looped folder. In the **Model** tab, start with **16K context** and **2K maximum response tokens**.
3. Choose **1** to run with the loop disabled, **2** for the kit default, or **3** to try another pass. A change applies the next time Strata starts.

The Windows kit targets NVIDIA GPUs with CUDA compute capability **12.0**. It was tested on an **RTX 5070 Ti with 16 GB of VRAM, 32 GB of RAM, and an SSD**.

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

## Pick up where you left off

**Session library** lets you open a saved chat or start a new conversation from the sidebar. **Checkpoints** capture the state of your work so you can select the session you want to resume at startup. When a conversation fills the model’s context, manual or automatic **context cleaning** can summarize earlier exchanges for the next stage.

**Long-term memory** is optional and managed separately. Review proposed memories against their sources, edit or remove entries, and pin important details for later conversations. Your files, saved sessions, and memories are organized in the Workspace you select.

| Choose a session at startup | Review long-term memory |
| --- | --- |
| [![Memory at Startup with the selected engine, model, and session](images/memory%20at%20startup.png)](images/memory%20at%20startup.png) | [![Long-term memory with saved entries, sources, and editing controls](images/long%20term%20memory.png)](images/long%20term%20memory.png) |

[Memory settings](images/settings%20memory.png)

## Mood Pulse and RPG

**Mood Pulse** animates a mandala behind the glass porthole in response to the tone the assistant expresses. While the assistant is idle, click the glass to switch between the mandala and the **HAL** visual mode.

<table>
  <tr>
    <td align="center"><a href="images/moodpulse%20wonder%20joy---%20playfull.png"><img src="images/moodpulse%20wonder%20joy---%20playfull.png" width="135" alt="Mood Pulse mandala showing a playful expression"></a><br>Playful</td>
    <td align="center"><a href="images/moodpulse%20mode%20HAL.png"><img src="images/moodpulse%20mode%20HAL.png" width="135" alt="HAL-style red light in the Mood Pulse porthole"></a><br>HAL</td>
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
