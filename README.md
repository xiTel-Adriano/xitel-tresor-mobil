# xiTel Passwort Tresor – Handy-App

Web-App (PWA) für Android: **https://xitel-adriano.github.io/xitel-tresor-mobil/** am Handy in Chrome öffnen und „App installieren“ wählen.

Dieses Repo enthält **nur den Programmcode** der App – keine Tresordateien, keine Keyfiles, keine Kennwörter.
Die App arbeitet offline und sendet nichts ins Internet.

Änderungen hier verändern die App auf allen Handys. Nur Administratoren dürfen schreiben; Zwei-Faktor-Anmeldung ist Pflicht.

## Zugangspasswort (ab 2.12.0)

Der Programmcode der App liegt hier nur verschlüsselt (AES-256-GCM, Schlüssel per PBKDF2 aus dem Zugangspasswort). Beim ersten Öffnen fragt die App einmal pro Gerät nach dem Zugangspasswort; danach startet sie direkt, auch offline. Das Passwort steht nicht in diesem Repository; die IT von xiTel gibt es weiter. Die Tresordaten sind davon unabhängig mit Master-Passwort und Keyfile verschlüsselt.
