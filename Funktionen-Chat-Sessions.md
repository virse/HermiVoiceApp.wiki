# Funktionen: Chat-Sessions
<div align="center"><img src="images/sessions.png" alt="Chat-Sessions mit Favoriten und Suche" width="300"></div>

**English Version below.**

HermiVoice organisiert deine Unterhaltungen mit Hermes in mehreren Sessions – wie Chat-Ordner, nur einfacher.

**Mehrere Sessions**
- Du kannst beliebig viele Sessions anlegen und zwischen ihnen wechseln.
- **Favoriten:** Markiere wichtige Sessions mit dem Stern, damit du sie schnell wiederfindest.

**Durchsuchbare Historie**
- Über das Suchfeld durchsuchst du den gesamten Verlauf.
- Zu jedem Treffer siehst du ein **Snippet** (Textausschnitt) und die **Trefferzahl**.

**Antworten im Lesefluss**
- Antworten erscheinen **tokenweise** als Streaming (SSE) – du liest mit, während Hermes schreibt.
- Bei Reasoning-Modellen zeigt ein **„Denkt…“-Block** den Gedankenprozess an.
- Markdown wird sauber gerendert: Code-Blöcke (**Tap zum Kopieren**), Tabellen, Überschriften, Listen und Zitate.
- Exportiere Gespräche als **Markdown** und teile sie über die Teilen-Schleuse mit anderen Apps.

**Synchronisation mit dem Gateway**
- Im Vordergrund fragt die App die Session **alle 20 Sekunden** beim Gateway ab.
- Das **Gateway ist die Quelle der Wahrheit**: Inhalte werden per Backfill übernommen, importiert und in beide Richtungen synchronisiert (Zwei-Wege-Sync).
- **Löschen:** Entfernst du eine Session, wird der Verlauf auch über die Server-API gelöscht (`DELETE /api/sessions/{id}` – best effort).

**Benachrichtigung**
- Läuft die App im Hintergrund, bekommst du eine Benachrichtigung, sobald die Antwort fertig ist – mit Ton und Textvorschau.
## English

HermiVoice organizes your conversations with Hermes in multiple sessions – like chat folders, only simpler.

**Multiple sessions**
- You can create any number of sessions and switch between them.
- **Favorites:** Star important sessions so you can find them quickly again.

**Searchable history**
- Use the search field to search the entire history.
- Each hit shows a **snippet** (text excerpt) and the **hit count**.

**Answers as you read**
- Answers appear **token by token** as streaming (SSE) – you read along while Hermes writes.
- With reasoning models, a **„Thinking…“ block** shows the reasoning process.
- Markdown is rendered cleanly: code blocks (**tap to copy**), tables, headings, lists, and quotes.
- Export conversations as **Markdown** and share them with other apps via the share gate.

**Synchronization with the gateway**
- In the foreground, the app polls the session **every 20 seconds** from the gateway.
- The **gateway is the source of truth**: content is adopted via backfill, imported, and synchronized in both directions (two-way sync).
- **Deleting:** When you delete a session, the history is also deleted via the server API (`DELETE /api/sessions/{id}` – best effort).

**Notification**
- When the app runs in the background, you receive a notification as soon as the answer is ready – with sound and a text preview.

