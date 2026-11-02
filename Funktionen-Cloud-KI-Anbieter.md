# Funktionen: Cloud-KI-Anbieter

**English Version below.**

Falls dein Hermes-Gateway mit einem Cloud-KI-Anbieter verbunden ist, verwaltet HermiVoice die Zugänge komfortabel für dich.

**Unterstützte Anbieter**
OpenRouter, OpenAI, Groq, Mistral, DeepSeek.

**Eigener API-Key je Anbieter**
- Du hinterlegst einen **verschlüsselten API-Key** pro Anbieter – deine Schlüssel liegen sicher auf dem Gerät.

**Primärmodell + Fallback**
- Für jeden Anbieter legst du ein **primäres Modell** und ein **Fallback-Modell** fest.
- Ist das Primärmodell nicht erreichbar, versucht die App automatisch das Fallback-Modell.

**Zustandslos**
- Für Cloud-Anbieter führt HermiVoice **keine Session-Verwaltung** – jeder Aufruf ist in sich abgeschlossen. Das Gateway bleibt die Quelle der Wahrheit.

**Zeitfenster für Antworten**
- **Erste Antwort (First Token):** einstellbar zwischen 10 Sekunden und 1 Minute, Standard 30 Sekunden, mit **Live-Countdown**.
- **Gesamtantwortzeit:** einstellbar zwischen 1 und 15 Minuten, Standard 5 Minuten. Bei Überschreitung hilft der **Reset-Button**.

**Fehlerbehandlung**
- Nach 30 Sekunden ohne erstes Token greift das **First-Token-Timeout**.
- Erkennt die App einen fehlgeschlagenen Turn (Signal: `hermes.failed`), zeigt sie die **Fallback-Notiz** „Primärmodell nicht erreichbar…“.
- Über **„Erneut senden“** (Retry) versuchst du die Nachricht einfach noch einmal.
## English

If your Hermes gateway is connected to a cloud AI provider, HermiVoice manages the access conveniently for you.

**Supported providers**
OpenRouter, OpenAI, Groq, Mistral, DeepSeek.

**Own API key per provider**
- You store one **encrypted API key** per provider – your keys stay safe on the device.

**Primary model + fallback**
- For each provider you set a **primary model** and a **fallback model**.
- If the primary model is unreachable, the app automatically tries the fallback model.

**Stateless**
- For cloud providers, HermiVoice does **no session management** – every call is self-contained. The gateway remains the source of truth.

**Time windows for answers**
- **First response (first token):** configurable between 10 seconds and 1 minute, default 30 seconds, with a **live countdown**.
- **Total response time:** configurable between 1 and 15 minutes, default 5 minutes. If it is exceeded, the **reset button** helps.

**Error handling**
- After 30 seconds without a first token, the **first-token timeout** kicks in.
- If the app detects a failed turn (signal: `hermes.failed`), it shows the **fallback note** „Primary model unreachable…“.
- Use **„Resend“** (retry) to try the message again.

