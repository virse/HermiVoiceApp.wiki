# Funktionen: Mehrere Hermes-Bots (Profile)
<div align="center"><img src="images/bots.png" alt="Auswahl des Hermes-Bot-Profils" width="300"></div>

**English Version below.**

Betreibst du mehrere Hermes-Agenten mit verschiedenen Aufgaben? HermiVoice verwaltet sie als **Bots (Profile)** – jeder mit eigener Identität, eigenem API-Key und eigener Modellwahl.

**Was ein Bot-Profil enthält**
- **Server-URL** zum Hermes-Gateway inklusive Profil-Prefix.
- Den **API-Key** des Bots.
- Die **Modellwahl** (zum Beispiel ein anderes Modell als bei deinem Hauptbot).

**Ansprechen über den Profil-Prefix-Pfad**
Jeder Bot wird über seinen eigenen Pfad angesprochen:

`https://<DEINE-DOMAIN>/p/<botname>/v1/chat/completions`

Dabei ist `<botname>` der Name des Bot-Profils in deinem Gateway.

**Wechsel zwischen Bots**
- Oben in der Topbar findest du das **Dropdown** zum Umschalten.
- Der aktive Bot wird **persistent gespeichert** – die App startet wieder mit dem zuletzt gewählten Profil.

**Einrichtung**
Trage in den Einstellungen für jeden Bot Server-URL, API-Key und gewünschtes Modell ein. Wie das im Detail geht, steht auf der Seite „[Einrichtung: App mit dem Hermes-Agent verbinden](Einrichtung-Hermes-Agent-verbinden)“.
## English

Do you run multiple Hermes agents with different tasks? HermiVoice manages them as **bots (profiles)** – each with its own identity, its own API key, and its own model choice.

**What a bot profile contains**
- **Server URL** to the Hermes gateway including the profile prefix.
- The bot's **API key**.
- The **model choice** (for example, a different model than your main bot).

**Addressing via the profile prefix path**
Each bot is addressed via its own path:

`https://<YOUR-DOMAIN>/p/<botname>/v1/chat/completions`

Here, `<botname>` is the name of the bot profile in your gateway.

**Switching between bots**
- The **dropdown** in the top bar lets you switch.
- The active bot is **stored persistently** – the app starts with the profile you selected last.

**Setup**
In the settings, enter server URL, API key, and the desired model for each bot. For details, see „[Setup: Connecting the App to the Hermes Agent](Einrichtung-Hermes-Agent-verbinden)“.

