# ShaetherLm

[English](#english) · [Français](#français)

## English

**ShaetherLm 1.8.0 — Work, create, and play with AI on Windows**

ShaetherLm is a free, multilingual AI workspace for Windows. Run a model on your PC or connect to a cloud service. Analyze documents, delegate multi-step tasks, or play a solo tabletop RPG.

**[Download ShaetherLm 1.8.0 for Windows](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.8.0/ShaetherLm.1.8.0.exe)**

Ask the agent to compare two PDFs. From the same reply, explore a short executive summary in one branch and a detailed comparison in another. Reopen either conversation later in **Sessions**.

### What's new in 1.8.0

- **Agent Desktop** - Agent-Venus Vision can inspect selected windows locally. Choose View only or Control; click, scroll, drag or type, and click Stop to stop control.
- **Agent, Memory and Display** - Updated controls and Desktop setup.

### Earlier improvements

- **Faster, lighter workspace** — Modular desktop code, smoother long conversations and on-demand loading of voice, PDFs and equations.
- **Vision 2.1** — A more natural gaze follows typing and pauses, with new expressions and transitions that yield to listening, speech and agent activity.
- **Agent and memory controls** — Repeated tool-cycle protection, configurable long-command handling, and independent A/B/C long-term memory profiles.
- **More flexible Strata** — Start and stop servers from Settings, switch models, see reasoning effort in the console, and configure context up to 512,000 tokens where supported.

### Conversations and branches

- **Message box** — Compact controls sit on the right. **Send** lights up as you type. **Context** shows how much of the context window is in use. Click it to jump to the latest message. The conversation library also shows text sent with images.
- **Conversation branches** — Right-click your message or a completed reply and choose **Create branch here**. In **Sessions**, give branches and sub-branches names and colors, or use **From** to return to the parent conversation.
- **Shared Workspace and memory** — Branches use the same Workspace files and share long-term memory when enabled. Returning to an earlier conversation does not undo file edits.

### AI engines

- ⚙️ **Switch between AI engines** — Run models locally with Strata, Ollama, or BeeLlama. Use Ollama’s cloud models or connect OpenAI, Anthropic, and other compatible APIs with your own key. Switch engines from within the app.
- **Qwen4 on Windows** — Choose [UD-IQ4_XS](https://github.com/sebast242-creator/Qwen4-35B-A3B-Abliterated-UD-IQ4_XS-for-Strata-on-Windows) for lower memory use, [UD-Q5_K_XL](https://github.com/sebast242-creator/Qwen4-35B-Abliterated-Q5-Loop-Strata-for-Windows) for a balance, or [UD-Q6_K_XL](https://github.com/sebast242-creator/Qwen4-35B-Abliterated-Q6-Loop-Strata-for-Windows) for the highest quantization precision of the three. The three optional Abliterated Loop kits (IQ4_XS v1.5, Q5_K_XL v1.6, Q6_K_XL v1.5) use **Strata 0.2.49**, Control **0.1.101** and the q4-lite CUDA 13 engine **0.1.101**. IQ4 defaults to Loop ×3; Q5 and Q6 default to ×2. Native T1 enforces `--spec 2` minimum; IQ4 uses automatic layer-major, while Q5/Q6 retain `STRATA_PREFILL_LAYER_MAJOR=0`. T1 and T2 use `--prefill auto`; T3 is unchanged. Q6 now starts at 32,768 tokens. [Get the Qwen4 kits on GitHub](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0). The app is a separate download; the kits fetch the model weights during setup.
- **Strata Console** — Open **Memory → Engine diagnostics → Console Strata** to see prompt reading and generation progress, the loaded Loop setting, VRAM and RAM use, loaded experts, disk throughput, and the last five requests. If Strata disconnects, the console keeps the last readings visible, marks them as out of date, and retries automatically. [See the console](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/EngineDiagConsole%20ON.png).

- **Agent-Venus 35BA3B Q5_K_M · Windows Kit v1.3** — Run text, coding tools and image analysis locally with Strata 0.2.49. The Vision kit starts at 65,536 tokens on port 8200 and uses a BF16 projector with dynamic GPU vision and local CPU fallback. The standalone kit runs without Loop. ShaetherLm 1.8.0 adds local Agent Desktop for this Vision model. A fresh install needs 115 GiB free on SSD. Already have the text kit? Run `REUSE-TEXT-KIT.cmd` in the new Vision folder to share weights. The local conversion of [bartowski’s GGUF](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF) requantizes twelve expert tensors to Q8_0 with some loss of precision. [Get the Vision kit](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0) · [Installation guide](https://github.com/sebast242-creator/Agent-Venus-35BA3B-Q5-K-M-Strata-for-Windows)

### Agent, tools, and documents

- 💬 **Rich chat** — Read Markdown, code, links, and LaTeX equations. Send follow-up instructions while the agent works.
- 🤖 **Agent mode** — Delegate multi-step tasks and use skills to give the agent reusable instructions.
- 🧰 **Built-in tools** — Inspect Word and Excel files, run calculations, edit project files, and run Python or approved commands through the app’s execution controls.
- **File shortcuts** — Right-click a local link and choose **Show in File Explorer**. To keep only the agent’s reply visible, turn off **Tools** in **Display**.
- **Scientific calculator** — The agent can use 29 functions to calculate distances, convert angles, or find the slope of a pyramid from its height and base.
- 📂 **Dedicated Workspace** — Choose the folder where the agent accesses your project files and saves its work.
- 📚 **Text and PDF tools** — Read long documents in sections and create PDFs from within the app.
- 🌐 **Web search and transcripts** — Search with DuckDuckGo, Brave, or Ollama Web. A companion utility can retrieve YouTube and Odysee transcripts when the source makes them available.
- 👁️ **Image analysis** — Use Groq with automatic selection of a compatible vision model.

### Voice

- 🎙️ **Dictation and read-aloud** — Dictate with Groq Whisper and listen to replies with Edge TTS. Follow the highlighted text, pause, and resume at your own pace. Read-aloud skips emoji and raw URLs.

### Memory and automation

- 🧠 **Context and long-term memory** — Clean up context manually or automatically. Cleanup skips inherited messages when saving memories, even in sub-branches. Optional long-term memory filters routine confirmations and reuses matching preferences. In **Ask** mode, it starts unchecked for a new profile and remembers your choice.
- 💾 **Saved sessions and checkpoints** — Reopen a conversation or resume work from a saved checkpoint.
- 📎 **Large tool results** — A short excerpt stays in the model’s context. The full result is saved in the Workspace so the agent can read it again when needed.
- 🔔 **Gong** — Right-click the message box, choose **Gong**, then enter a message and a delay. Schedule a single send or repeat it at regular intervals, with an optional chime. If the agent is busy, Gong waits a full interval before trying again. For a 30-minute timer, that means another 30 minutes.
- 🔌 **n8n automation** — Connect an optional n8n instance so the agent can trigger workflows you authorize.

### Mood Pulse and role-playing

- 🎭 **Mood Pulse** — Click the glass while the assistant is idle to cycle through **Presence → HAL → Iris → Vision** with animated transitions. In Vision, Aether shifts her gaze as she thinks, smiles, winks and moves her lips in time with speech. **Read aloud from here** can replay the expression saved with a reply.
- **Vision 2.1** — At rest, Aether breathes, blinks and glances around on her own. Sleep and wake transitions are gradual, and expressions can carry over and blend as the activity changes. While she is thinking, her gaze can follow the pointer across the porthole, and tapping the glass triggers a ripple and a reaction. Animations preload progressively in a cache capped at 36 MiB and run locally without extra model calls.
- 🎲 **Solo tabletop RPG** — The AI acts as game master. Start the included adventure, resume a saved game, or import your own scenario.

*ShaetherLm © Sébast242 · Built for Windows with Python and Tkinter*

---

## Français

**ShaetherLm 1.8.0 — Travaillez, créez et jouez avec l’IA sur Windows**

ShaetherLm est un espace de travail IA gratuit et multilingue pour Windows. Faites tourner un modèle sur votre PC ou connectez un service cloud. Analysez des documents, confiez des tâches en plusieurs étapes à un agent ou jouez à un jeu de rôle sur table en solo.

**[Télécharger ShaetherLm 1.8.0 pour Windows](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.8.0/ShaetherLm.1.8.0.exe)**

Demandez à l’agent de comparer deux PDF. À partir de sa réponse, préparez une synthèse en quelques lignes dans une branche et une comparaison détaillée dans une autre. Retrouvez les deux conversations dans **Sessions**.

### Nouveautés de la 1.8.0

- **Agent Desktop** - Agent-Venus Vision analyse les fenêtres sélectionnées en local. Choisissez View only ou Control ; cliquez, faites défiler, saisissez du texte. Le bouton Stop met fin au contrôle.
- **Agent, Memory et Display** - Réglages actualisés.

### Améliorations précédentes

- **Espace de travail plus fluide** — Code modularisé, historiques longs plus réactifs et chargement à la demande de la voix, des PDF et des équations.
- **Vision 2.1** — Le regard accompagne la frappe et les hésitations, avec de nouvelles expressions et des transitions interrompues par l'écoute, la parole ou l'activité de l'agent.
- **Agent et mémoire** — Protection contre les cycles répétitifs, gestion des commandes longues et profils de mémoire longue durée indépendants A/B/C.
- **Strata plus souple** — Démarrage et arrêt depuis Settings, changement de modèle, niveau de raisonnement dans la console et réglage du contexte jusqu'à 512 000 tokens selon le modèle et le matériel.

### Conversations et branches

- **Zone de saisie** — Les commandes sont regroupées à droite. **Send** s’allume dès la saisie. Cliquez sur **Context** pour revenir au dernier message et consultez la jauge pour suivre le remplissage du contexte. La bibliothèque conserve aussi le texte envoyé avec une image.
- **Branches de conversation** : faites un clic droit sur votre message ou sur une réponse terminée, puis choisissez **Create branch here**. Dans **Sessions**, donnez un nom et une couleur aux branches et sous-branches. Le bouton **From** vous ramène à la conversation parente.
- **Workspace et mémoire partagés** : les branches utilisent les mêmes fichiers du Workspace et partagent la mémoire à long terme si elle est activée. Revenir à une conversation antérieure n’annule pas les modifications apportées aux fichiers.

### Moteurs IA

- ⚙️ **Moteurs interchangeables** — Faites tourner vos modèles en local avec Strata, Ollama ou BeeLlama. Utilisez les modèles cloud d’Ollama ou connectez OpenAI, Anthropic et d’autres API compatibles avec votre clé. Changez de moteur depuis l’application.
- **Qwen4 sous Windows** — Choisissez [UD-IQ4_XS](https://github.com/sebast242-creator/Qwen4-35B-A3B-Abliterated-UD-IQ4_XS-for-Strata-on-Windows) pour économiser de la mémoire, [UD-Q5_K_XL](https://github.com/sebast242-creator/Qwen4-35B-Abliterated-Q5-Loop-Strata-for-Windows) pour un compromis, ou [UD-Q6_K_XL](https://github.com/sebast242-creator/Qwen4-35B-Abliterated-Q6-Loop-Strata-for-Windows) pour la quantification la plus précise des trois. Les trois kits optionnels Abliterated Loop (IQ4_XS v1.5, Q5_K_XL v1.6, Q6_K_XL v1.5) utilisent **Strata 0.2.49**, Control **0.1.101** et le moteur q4-lite CUDA 13 **0.1.101**. IQ4 utilise le Loop ×3 par défaut, Q5 et Q6 le ×2. En T1 natif, `--spec 2` au minimum ; Layer-major automatique pour IQ4, `STRATA_PREFILL_LAYER_MAJOR=0` conservé pour Q5/Q6. T1 et T2 utilisent `--prefill auto` ; T3 reste inchangé. Le Q6 démarre désormais à 32 768 tokens. [Retrouvez les kits sur GitHub](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0). L’application se télécharge séparément ; les kits récupèrent les poids pendant l’installation.
- **Console Strata** — Ouvrez **Memory → Engine diagnostics → Console Strata** pour suivre la lecture du prompt et la génération, le réglage Loop chargé, l’utilisation de la VRAM et de la RAM, les experts chargés, le débit disque et les cinq dernières requêtes. En cas de coupure, la console conserve les dernières mesures, indique qu’elles ne sont plus à jour et tente de se reconnecter automatiquement. [Voir la console](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/EngineDiagConsole%20ON.png).

- **Agent-Venus 35BA3B Q5_K_M · Kit Windows v1.3** — Le kit Vision permet de travailler en local avec Strata 0.2.49 sur du texte, du code et des images. Le profil démarre à 65 536 tokens sur le port 8200. Le projecteur BF16 utilise la vision GPU dynamique avec secours CPU local. Le serveur fonctionne sans Loop. ShaetherLm 1.8.0 permet le pilotage des fenêtres avec Agent Desktop pour ce modèle Vision. Prévoyez 115 Gio libres sur SSD pour une installation complète. Si le kit Texte est déjà installé, lancez `REUSE-TEXT-KIT.cmd` dans le nouveau dossier Vision pour partager les poids. La conversion locale du [GGUF de bartowski](https://huggingface.co/bartowski/Agent-Venus-35BA3B-GGUF) requantifie douze tenseurs d’experts en Q8_0 avec une légère perte de précision. [Télécharger le kit Vision](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0) · [Guide d’installation](https://github.com/sebast242-creator/Agent-Venus-35BA3B-Q5-K-M-Strata-for-Windows)

### Agent, outils et documents

- 💬 **Chat enrichi** — Affichez du Markdown, du code, des liens et des équations LaTeX. Envoyez une précision à l’agent pendant qu’il travaille.
- 🤖 **Mode Agent** — Confiez-lui des tâches en plusieurs étapes et donnez-lui des consignes réutilisables grâce aux *skills*.
- 🧰 **Outils intégrés** — Consultez des fichiers Word et Excel, effectuez des calculs, modifiez les fichiers de votre projet et exécutez du Python ou des commandes approuvées via les contrôles de l’application.
- **Accès aux fichiers** : faites un clic droit sur un lien local et choisissez **Show in File Explorer**. Pour ne voir que la réponse de l’agent, décochez **Tools** dans **Display**.
- **Calculatrice scientifique** : l’agent dispose de 29 fonctions pour calculer des distances, convertir des angles ou déterminer la pente d’une pyramide à partir de sa hauteur et du côté de sa base.
- 📂 **Workspace dédié** — Choisissez le dossier dans lequel l’agent accède à vos fichiers de projet et enregistre ses créations.
- 📚 **Textes et PDF** — Parcourez les longs documents par sections et créez des PDF depuis l’application.
- 🌐 **Recherche Web et transcriptions** — Recherchez avec DuckDuckGo, Brave ou Ollama Web. Un utilitaire complémentaire récupère les transcriptions YouTube et Odysee lorsque la source les rend disponibles.
- 👁️ **Analyse d’images** — Utilisez Groq avec sélection automatique d’un modèle de vision compatible.

### Voix

- 🎙️ **Dictée et lecture à voix haute** — Dictez avec Groq Whisper et écoutez les réponses avec Edge TTS. Suivez le texte, mettez la lecture en pause et reprenez à votre rythme. La lecture ignore les émojis et les URL brutes.

### Mémoire et automatisation

- 🧠 **Contexte et mémoire à long terme** — Nettoyez le contexte manuellement ou automatiquement. Le nettoyage évite de mémoriser à nouveau les messages hérités, même dans une sous-branche. La mémoire à long terme filtre les confirmations de routine et regroupe les préférences similaires. En mode **Ask**, elle est décochée pour un nouveau profil. L’application retient ensuite votre choix.
- 💾 **Sessions sauvegardées et checkpoints** — Rouvrez une conversation ou reprenez un travail à partir d’un point de contrôle.
- 📎 **Résultats d’outils volumineux** — Un extrait reste dans le contexte du modèle. Le résultat complet est enregistré dans le Workspace et l’agent peut le relire au besoin.
- 🔔 **Gong** — Faites un clic droit dans la zone de saisie, choisissez **Gong**, puis indiquez le message et le délai. Programmez un envoi unique ou répété, avec ou sans son. Si l’agent travaille encore à l’échéance, Gong reporte l’envoi d’un intervalle complet. Par exemple, pour un délai de 30 minutes, il réessaie 30 minutes plus tard.
- 🔌 **Automatisation avec n8n** — Connectez une instance n8n pour que l’agent puisse déclencher les workflows que vous autorisez.

### Mood Pulse et jeu de rôle

- 🎭 **Mood Pulse** — Au repos, cliquez sur le hublot pour passer entre **Presence**, **HAL**, **Iris** et **Vision** avec des transitions animées. En mode Vision, Aether déplace son regard lorsqu’elle réfléchit, sourit, fait des clins d’œil et synchronise ses lèvres avec la voix. **Read aloud from here** reprend aussi l’expression associée à la réponse lorsqu’elle est disponible.
- **Vision 2.1** — Au repos, Aether respire, cligne des yeux et déplace spontanément son regard. Elle s’endort et se réveille progressivement ; ses expressions évoluent avec l’activité et peuvent se combiner plutôt que de disparaître d’un coup. Pendant la réflexion, son regard peut suivre la souris sur le hublot et un tapotement déclenche une onde et une réaction. Les animations sont préchargées progressivement dans un cache limité à 36 Mio et s’exécutent localement, sans appel supplémentaire au modèle.
- 🎲 **Jeu de rôle sur table en solo** — L’IA mène la partie. Lancez l’aventure incluse, reprenez une partie sauvegardée ou importez votre propre scénario.

*ShaetherLm © Sébast242 · Application Windows développée en Python/Tkinter*