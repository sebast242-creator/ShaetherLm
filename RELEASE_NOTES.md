**ShaetherLm 1.4** is a free, multilingual AI workspace for Windows. Work with a model running on your PC, give an agent a task in your project folder, and pick up where you left off from a saved session.

## What's new in 1.4

- **Session library.** Start a new conversation or switch between saved chat sessions from the sidebar.
- **Strata Looped.** Run Qwen3.8-Flash-Next 125B Gyro-S with the Looped adapter and choose one, two, or three passes in Settings.
- **Consistent controls.** Follow and Pause use the same dark steel finish as the toolbar. Continue and Settings use the same finish on the startup screen.

## Download and start

1. Download **ShaetherLm.exe** from **Assets** below. The portable app runs directly from a folder where Windows lets you save files.
2. In **Settings → Connection**, choose your engine or provider. Local engines and models are set up separately. OpenAI supports an API key or sign-in with an eligible ChatGPT account.
3. In **Settings → Assistant**, choose your **Workspace**. Send a message, attach a document, or enable **Agent** to give the assistant a task. Open **User guide (EN)** or **User guide (FR)** in Settings for illustrated instructions.

## What you can do

- 🤖 **Work with an agent.** Research a topic, read documents, search project files, run Python or approved commands, and create files or PDFs. Send clarifications while the agent works. Add skills and connect n8n workflows if you use them.
- 🧠 **Keep working across sessions.** Clean up the context, save a checkpoint, and choose which session to resume at startup. Review and edit optional long-term memory.
- 🎙️ **Work with voice and images.** Dictate with Groq Whisper, analyze images with Groq vision, and listen to replies with Microsoft Edge TTS. Choose when the agent can run commands and which online services to enable.
- 🎭 **Explore Mood Pulse.** Watch the animated mandala respond to the assistant’s tone, or switch to the HAL visual mode.
- 🎲 **Play a tabletop adventure.** Open **RPG** at startup to create a character and play *Les Trois Coups de la montagne*, the included French-language adventure. Resume a saved game or import another adventure.

### Free tabletop adventures to adapt

**🇫🇷 Français**

- *L’Académie des aventuriers* pour débuter, ou *Sur la piste de l’artefact* pour une campagne en quatre parties. [Astrenor](https://astrenor.com/fr/telechargements.html)
- Un court donjon pour Cairn, avec une carte et des rencontres à négocier. [Le Tombeau de la Fée Mégissière](https://balthazar-rebel.itch.io/tomb-of-the-fey-fellmonger-fr)

**🇬🇧 English**

- Investigate a string of disappearances in this Cairn adventure. [Trouble in Twin Lakes](https://cairnrpg.com/adventures/first-party/cas-1/)
- A classic haunted-house investigation included in the *Call of Cthulhu* Quick-Start Rules. [The Haunting](https://www.chaosium.com/cthulhu-quickstart/)

To play one in ShaetherLm, prepare a ZIP with `joueur.md`, `histoire.md`, `regles.md`, and `carnet.md`. Add any reference PDFs to the same ZIP, then choose **RPG → Import adventure…**.

## Optional local models and kits

### New in 1.4 · Strata Looped with Qwen3.8-Flash-Next 125B Gyro-S

Download **ShaetherLm_Strata_Looped_Kit_v1.0.zip** from **Assets**. Run **INSTALL.cmd**, select your existing Gyro-S folder, then select the new Looped folder in **Settings → Connection → Strata**. The kit reuses your Gyro-S weights and downloads the adapter and the required NVIDIA libraries. [Strata + Gyro-S base kit](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.3/ShaetherLm_Strata_Kit_v1.3_0.2.23.zip) · [Looped adapter by alesha-pro](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next)

For a first run, set **Context** to **16K** and **Max response tokens** to **2K** in the **Model** tab. In **Connection**, choose **1** to disable the loop, **2** for the kit default, or **3** to try another pass. The setting applies the next time Strata starts.

The Windows kit targets NVIDIA GPUs with CUDA compute capability **12.0**. It was tested on an **RTX 5070 Ti with 16 GB of VRAM, 32 GB of RAM, and an SSD**.

### Qwen Loop · Qwen3.8-27B IQ4_XS

**Qwen3.8-27B-i1-IQ4_XS-LOOP** combines a Qwen3.8-27B IQ4_XS conversion for NInfer with the Looped Qwen adapter. The Windows reference setup was tested on an **RTX 5070 Ti with 16 GB of VRAM**, using **80K context, a 14K response budget, 3 passes, and XHigh reasoning**. Observed average generation speed was **30+ tok/s** on the test setup.

In **Settings → Connection → Qwen Loop**, select the prepared NInfer server folder. [Qwen Loop model and Windows setup on Hugging Face](https://huggingface.co/sebast242/Qwen3.8-27B-i1-IQ4_XS-LOOP)

### Strata and BeeLlama

The **Strata + Gyro-S** kit helps you set up **Qwen3.8-Flash-Next 125B MoE**. The reference configuration uses an RTX 5070 Ti with 16 GB of VRAM, 32 GB of RAM, and an SSD. The **BeeLlama + Qwen3.8-27B** kit provides another local setup. Both kits and their SHA-256 files are available under **Assets** on the [v1.3 release](https://github.com/sebast242-creator/ShaetherLm/releases/tag/v1.3).

[Project README](https://github.com/sebast242-creator/ShaetherLm#readme) · [Interface screenshots](https://github.com/sebast242-creator/ShaetherLm/tree/main/images) · [Privacy policy](https://github.com/sebast242-creator/ShaetherLm/blob/main/privacy.md)

**ShaetherLm © Sébast242** · Freeware · [Support the project on Ko-fi](https://ko-fi.com/shaetherlm)
