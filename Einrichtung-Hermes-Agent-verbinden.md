# Einrichtung: App mit dem Hermes-Agent verbinden
<div align="center"><img src="images/settings_server.png" alt="Server-Einstellungen: URL und API-Key" width="300"></div>

**English Version below.**

In wenigen Minuten verbindest du HermiVoice mit deinem Hermes-Agent. Du brauchst:
- Ein laufendes **Hermes-Gateway** mit **OpenAI-kompatibler Chat-Completions-API** (`/v1/chat/completions`).
- Einen **API-Key** des Gateways (bzw. eigene Keys je Bot).
- Die installierte HermiVoice-App (siehe „[Installation & Update](Installation-und-Update)“).

**Wichtig zur Verbindung: HTTP, HTTPS und Reverse-Proxy**
- Das Gateway selbst spricht **HTTP im Klartext** – es unterstützt kein HTTPS.
- Damit deine Daten verschlüsselt übertragen werden, empfiehlt sich ein **Reverse-Proxy** (zum Beispiel nginx) vor dem Gateway.
- Aufbau: **App → HTTPS → Reverse-Proxy → HTTP → Gateway**.
- Die App sendet den API-Key als **Bearer-Header** (`Authorization: Bearer <KEY>`).

**URL-Muster**
- Ein Bot (Standard): `https://<DEINE-DOMAIN>/v1/chat/completions`
- Multiplex-Profile: `https://<DEINE-DOMAIN>/p/<bot>/v1/chat/completions`

Ersetze `<DEINE-DOMAIN>` durch deine Domain (oder die IP-Adresse deines Servers) und `<bot>` durch den Namen des Bot-Profils.

**Schritt für Schritt**
1. **App öffnen** und in die **Einstellungen** wechseln.
2. **Server-URL** eintragen – das Muster von oben, zum Beispiel `https://meinedomain.example/v1/chat/completions`.
3. **API-Key** eintragen – den Key deines Gateways bzw. deines Bots. Die App speichert ihn **verschlüsselt**.
4. **Optional: Bot-Profil** wählen, wenn dein Gateway Multiplex-Profile nutzt.
5. **Zurück zum Chat** und eine kurze Testnachricht senden. Erscheint die Antwort, ist alles verbunden.

**Tipps**
- Ohne Reverse-Proxy: Direkt im lokalen Netz lautet die URL zum Beispiel `http://192.168.1.50:8080/v1/chat/completions` (IP und Port deines Geräts).
- Die App zeigt eine **Warnung (Toast)**, sobald du eine `http://`-Adresse eingibst, die **außerhalb deines lokalen Netzes** liegt – etwa eine öffentliche IP oder eine Domain ohne HTTPS.
- Mehrere Bots: Trage je Bot einen eigenen **API-Key** und eine eigene **Modellwahl** ein, siehe „[Funktionen: Mehrere Hermes-Bots (Profile)](Funktionen-Mehrere-Hermes-Bots-Profile)“.
## English

In a few minutes you connect HermiVoice to your Hermes agent. You need:
- A running **Hermes gateway** with **OpenAI-compatible chat completions API** (`/v1/chat/completions`).
- An **API key** of the gateway (or own keys per bot).
- The installed HermiVoice app (see „[Installation & Update](Installation-und-Update)“).

**Important about the connection: HTTP, HTTPS, and the reverse proxy**
- The gateway itself speaks **plain HTTP** – it does not support HTTPS.
- To transfer your data encrypted, a **reverse proxy** (for example nginx) in front of the gateway is recommended.
- Setup: **app → HTTPS → reverse proxy → HTTP → gateway**.
- The app sends the API key as a **Bearer header** (`Authorization: Bearer <KEY>`).

**URL patterns**
- One bot (standard): `https://<YOUR-DOMAIN>/v1/chat/completions`
- Multiplex profiles: `https://<YOUR-DOMAIN>/p/<bot>/v1/chat/completions`

Replace `<YOUR-DOMAIN>` with your domain (or your server's IP address) and `<bot>` with the bot profile name.

**Step by step**
1. **Open the app** and go to **settings**.
2. Enter the **server URL** – the pattern from above, for example `https://mydomain.example/v1/chat/completions`.
3. Enter the **API key** – the key of your gateway or bot. The app stores it **encrypted**.
4. **Optional: choose the bot profile** if your gateway uses multiplex profiles.
5. **Back to chat** and send a short test message. If the answer appears, everything is connected.

**Tips**
- Without a reverse proxy: Directly in the local network, the URL looks like `http://192.168.1.50:8080/v1/chat/completions`, for example (your device's IP and port).
- The app shows a **warning (toast)** as soon as you enter an `http://` address **outside your local network** – for example a public IP or a domain without HTTPS.
- Multiple bots: Enter an **API key** and a **model choice** per bot, see „[Features: Multiple Hermes Bots (Profiles)](Funktionen-Mehrere-Hermes-Bots-Profile)“.

