# ShaetherLm

[English](#english) · [Français](#français)

## English

**ShaetherLm 1.6.0 — Work, create, and play with AI on Windows**

ShaetherLm is a free, multilingual AI workspace for Windows. Run a model on your PC or connect to a cloud service. Analyze documents, delegate multi-step tasks, or play a solo tabletop RPG.

**[Download ShaetherLm 1.6.0 for Windows](https://github.com/sebast242-creator/ShaetherLm/releases/latest)**

Ask the agent to compare two PDFs. From the same reply, explore a short executive summary in one branch and a detailed comparison in another. Reopen either conversation later in **Sessions**.

Early users report hundreds of hours of use in total, including multi-hour sessions without encountering bugs.

### What’s new in 1.6.0

- **Strata Console** — Open **Memory → Engine diagnostics → Console Strata** to see prompt reading and generation progress, the loaded Loop setting, VRAM and RAM use, loaded experts, disk throughput, and the last five requests. If Strata disconnects, the console keeps the last readings visible, marks them as out of date, and retries automatically. [See the console](images/EngineDiagConsole%20ON.png).
- **More room to type** — The compact controls sit to the right of the input box. **Context** shows how much of the context window is used and jumps to the latest message when clicked. **Send** lights up when you start typing.
- **Smoother image messages and read-aloud** — Text sent with an image now appears in the conversation library, and **Send** becomes available again when processing ends, fails, or is canceled. Read-aloud skips emoji and raw URLs.
- **Mood Pulse interaction** — While the assistant is thinking, move your cursor over the porthole to attract its gaze, or click for a ripple.

### Conversations and branches

- **Conversation branches** — Right-click your message or a completed reply and choose **Create branch here**. In **Sessions**, give branches and sub-branches names and colors, or use **From** to return to the parent conversation.
- **Shared Workspace and memory** — Branches use the same Workspace files and share long-term memory when enabled. Returning to an earlier conversation does not undo file edits.

### AI engines

- ⚙️ **Switch between AI engines** — Run models locally with Strata, Ollama, or BeeLlama. Use Ollama’s cloud models or connect OpenAI, Anthropic, and other compatible APIs with your own key. Switch engines from within the app.
- **Qwen4 on Windows** — The optional [IQ4_XS Abliterated Loop kit v1.0](https://github.com/sebast242-creator/ShaetherLm/releases/latest) installs **Strata 0.2.33** with Control **0.1.83** and the CUDA 13 engine **0.1.83**. Download the app and kit separately. The kit includes the Loop adapter and downloads the model weights during setup.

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

- 🎙️ **Dictation and read-aloud** — Dictate with Groq Whisper and listen to replies with Edge TTS. Follow the highlighted text, pause, and resume at your own pace.

### Memory and automation

- 🧠 **Context and long-term memory** — Clean up context manually or automatically. Cleanup skips inherited messages when saving memories, even in sub-branches. Optional long-term memory filters routine confirmations and reuses matching preferences. In **Ask** mode, it starts unchecked for a new profile and remembers your choice.
- 💾 **Saved sessions and checkpoints** — Reopen a conversation or resume work from a saved checkpoint.
- 📎 **Large tool results** — A short excerpt stays in the model’s context. The full result is saved in the Workspace so the agent can read it again when needed.
- 🔌 **n8n automation** — Connect an optional n8n instance so the agent can trigger workflows you authorize.

### Mood Pulse and role-playing

- 🎭 **Mood Pulse** — Click the glass while the assistant is idle to cycle through **Mandala → HAL → Vision** with animated transitions. In Vision, Aether shifts her gaze as she thinks, smiles, winks and moves her lips in time with speech. **Read aloud from here** can replay the expression saved with a reply.
- 🎲 **Solo tabletop RPG** — The AI acts as game master. Start the included adventure, resume a saved game, or import your own scenario.

*ShaetherLm © Sébast242 · Built for Windows with Python and Tkinter*

---

## Français

**ShaetherLm 1.6.0 — Travaillez, créez et jouez avec l’IA sur Windows**

ShaetherLm est un espace de travail IA gratuit et multilingue pour Windows. Faites tourner un modèle sur votre PC ou connectez un service cloud. Analysez des documents, confiez des tâches en plusieurs étapes à un agent ou jouez à un jeu de rôle sur table en solo.

**[Télécharger ShaetherLm 1.6.0 pour Windows](https://github.com/sebast242-creator/ShaetherLm/releases/latest)**

Demandez à l’agent de comparer deux PDF. À partir de sa réponse, préparez une synthèse en quelques lignes dans une branche et une comparaison détaillée dans une autre. Retrouvez les deux conversations dans **Sessions**.

D’après les premiers retours, plusieurs personnes totalisent des centaines d’heures d’utilisation, dont des sessions de plusieurs heures sans bug signalé.

### Nouveautés de la version 1.6.0

- **Console Strata** : ouvrez **Memory → Engine diagnostics → Console Strata** pour suivre la lecture du prompt et la génération, le réglage Loop chargé, l’utilisation de la VRAM et de la RAM, les experts chargés, le débit disque et les cinq dernières requêtes. En cas de coupure, la console conserve les dernières mesures, indique qu’elles ne sont plus à jour et tente de se reconnecter automatiquement. [Voir la console](images/EngineDiagConsole%20ON.png).
- **Plus de place pour écrire** : les commandes compactes sont regroupées à droite de la zone de saisie. **Context** indique l’espace de contexte utilisé et ramène au dernier message en un clic. **Send** s’allume dès que vous commencez à écrire.
- **Envoi d’images et lecture à voix haute** : le texte envoyé avec une image apparaît désormais dans la bibliothèque de conversations. **Send** se réactive à la fin du traitement, même en cas d’erreur ou d’annulation. La lecture à voix haute ignore les émojis et les URL brutes.
- **Interaction avec Mood Pulse** : pendant que l’assistant réfléchit, passez le curseur sur le hublot pour attirer son regard, ou cliquez pour déclencher une onde.

### Conversations et branches

- **Branches de conversation** : faites un clic droit sur votre message ou sur une réponse terminée, puis choisissez **Create branch here**. Dans **Sessions**, donnez un nom et une couleur aux branches et sous-branches. Le bouton **From** vous ramène à la conversation parente.
- **Workspace et mémoire partagés** : les branches utilisent les mêmes fichiers du Workspace et partagent la mémoire à long terme si elle est activée. Revenir à une conversation antérieure n’annule pas les modifications apportées aux fichiers.

### Moteurs IA

- ⚙️ **Moteurs interchangeables** — Faites tourner vos modèles en local avec Strata, Ollama ou BeeLlama. Utilisez les modèles cloud d’Ollama ou connectez OpenAI, Anthropic et d’autres API compatibles avec votre clé. Changez de moteur depuis l’application.
- **Qwen4 sous Windows** — Le [kit facultatif IQ4_XS Abliterated Loop v1.0](https://github.com/sebast242-creator/ShaetherLm/releases/latest) installe **Strata 0.2.33** avec Control **0.1.83** et le moteur CUDA 13 **0.1.83**. L’application et le kit se téléchargent séparément. Le kit inclut l’adaptateur Loop et télécharge les poids du modèle pendant l’installation.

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

- 🎙️ **Dictée et lecture à voix haute** — Dictez avec Groq Whisper et écoutez les réponses avec Edge TTS. Suivez le texte, mettez la lecture en pause et reprenez à votre rythme.

### Mémoire et automatisation

- 🧠 **Contexte et mémoire à long terme** — Nettoyez le contexte manuellement ou automatiquement. Le nettoyage évite de mémoriser à nouveau les messages hérités, même dans une sous-branche. La mémoire à long terme filtre les confirmations de routine et regroupe les préférences similaires. En mode **Ask**, elle est décochée pour un nouveau profil. L’application retient ensuite votre choix.
- 💾 **Sessions sauvegardées et checkpoints** — Rouvrez une conversation ou reprenez un travail à partir d’un point de contrôle.
- 📎 **Résultats d’outils volumineux** — Un extrait reste dans le contexte du modèle. Le résultat complet est enregistré dans le Workspace et l’agent peut le relire au besoin.
- 🔌 **Automatisation avec n8n** — Connectez une instance n8n pour que l’agent puisse déclencher les workflows que vous autorisez.

### Mood Pulse et jeu de rôle

- 🎭 **Mood Pulse** — Au repos, cliquez sur le hublot pour passer de **Mandala** à **HAL**, puis à **Vision** avec des transitions animées. En mode Vision, Aether déplace son regard lorsqu’elle réfléchit, sourit, fait des clins d’œil et synchronise ses lèvres avec la voix. **Read aloud from here** reprend aussi l’expression associée à la réponse lorsqu’elle est disponible.
- 🎲 **Jeu de rôle sur table en solo** — L’IA mène la partie. Lancez l’aventure incluse, reprenez une partie sauvegardée ou importez votre propre scénario.

*ShaetherLm © Sébast242 · Application Windows développée en Python/Tkinter*
