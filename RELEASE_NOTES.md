**ShaetherLm 1.4** is a free, multilingual AI workspace for Windows. Work with a model running on your PC, give an agent a task in your project folder, and pick up where you left off from a saved session.

## What's new in 1.4

- **Session library.** Start a new conversation or switch between saved chat sessions from the sidebar.
- **Strata on Windows.** Run Qwen4 35B with the IQ4_XS kit at three Loop passes or the Q5_K_XL kit in standard mode.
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

## Qwen4 35B on Windows with Strata

Two optional kits set up Qwen4-35B-A3B for local use. Extract the kit, run **INSTALL.cmd**, then select its folder and generated profile in **Settings → Connection → Strata**. The installer can reuse GGUF files you already downloaded.

Both configurations were tested on an RTX 5070 Ti with 16 GB of VRAM, 32 GB of system RAM, and an SSD, with a **119K context window**.

### IQ4_XS Loop · 3 passes

Strata loaded the Loop adapter at three passes. In one completed request, it processed a 57,022-token prompt and generated 1,387 tokens at 65.7 tok/s.

[Download the Windows kit](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Strata_Qwen4_35B_IQ4_XS_Loop_Windows_Kit_v1.0.zip) · [SHA‑256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Strata_Qwen4_35B_IQ4_XS_Loop_Windows_Kit_v1.0.zip.sha256)

![Strata console running Qwen4 35B IQ4_XS Loop](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/Qwen4-35B-A3B-IQ4_XS_Strata%20LOOPED%20.png)

### Q5_K_XL · Standard mode

The Q5 kit runs in standard mode. Generation ranged from 56 to 82 tok/s across several requests in the reference session.

[Download the Windows kit](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Strata_Qwen4_35B_Q5_Windows_Kit_v1.0.zip) · [SHA‑256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Strata_Qwen4_35B_Q5_Windows_Kit_v1.0.zip.sha256)

![Strata console running Qwen4 35B Q5_K_XL](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/Qwen4-35B-A3B_Q5_K_XL_Strata%20.png)

[Project README](https://github.com/sebast242-creator/ShaetherLm#readme) · [Interface screenshots](https://github.com/sebast242-creator/ShaetherLm/tree/main/images) · [Privacy policy](https://github.com/sebast242-creator/ShaetherLm/blob/main/privacy.md)

**ShaetherLm © Sébast242** · Freeware · [Support the project on Ko-fi](https://ko-fi.com/shaetherlm)
