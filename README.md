# site/

Die öffentliche Seite unter `myyugi-insights.de`. Zwei statische Dateien, kein Build,
keine Abhängigkeiten — alles Nötige steht inline in der jeweiligen Datei.

```
index.html                       →  /                          Platzhalter
confirmation-successful/
  index.html                     →  /confirmation-successful    Landeseite nach der Registrierung
```

## Wozu die zweite Seite da ist

Sie ist der Landeplatz des Bestätigungslinks aus der Registrierungs-Mail. Supabase prüft den
Token **serverseitig** und leitet erst danach hierher weiter — die Bestätigung ist also schon
passiert, wenn diese Seite erscheint. Sie bestätigt es nur fürs Auge.

Ohne sie zeigt der Browser direkt nach einem erfolgreichen Schritt eine Fehlerseite, weil die
Site URL sonst auf `http://localhost:3000` steht und dort bei einer Desktop-Anwendung nichts
lauscht.

Die Adresse muss deshalb genau mit **Supabase → Authentication → URL Configuration →
Site URL** übereinstimmen. Ändert sich hier der Ordnername, ändert sich dort das Feld.

Das Passwort-Zurücksetzen benutzt dagegen bewusst **keinen** Link, sondern einen Code in der
Mail: Dort muss die Anwendung selbst an das Token, und Supabase hängt es als
URL-*Fragment* an, das den Server nie erreicht.

## Veröffentlichen

**GitHub Pages.** Ein eigenes, öffentliches Repository (z. B. `myyugi-site`) anlegen, den
**Inhalt** dieses Ordners hineinlegen und unter *Settings → Pages* aus dem `main`-Branch,
Ordner `/ (root)`, ausliefern. Nicht das Anwendungsprojekt dafür benutzen.

Damit läuft es ohne jede DNS-Änderung unter
`https://<benutzername>.github.io/<repo>/confirmation-successful/`.

Die Dateien enthalten **keine absoluten Pfade** — kein Bild, kein Stylesheet, keine
Schriftart von außen, Favicon als Data-URI. Deshalb funktionieren sie unter jedem Basispfad,
auch unter `/<repo>/`. Wer sie woanders hinlegt, muss nichts anpassen.

Eine eigene Subdomain (`confirm.<domain>` per CNAME auf `<benutzername>.github.io`) ist
jederzeit nachrüstbar und ändert nur die Site URL in Supabase. Die Nameserver bleiben dabei
bei INWX, und die Einträge für den Mailversand werden nicht angefasst.

Ordnerstruktur beibehalten: `confirmation-successful/index.html` ergibt die saubere URL
`/confirmation-successful/` ohne `.html`.

## Startseite

`index.html` ist ausdrücklich ein Platzhalter und kann jederzeit gegen die echte Produktseite
getauscht werden. Die Bestätigungsseite liegt auf einem eigenen Pfad, damit genau das ohne
Nebenwirkungen möglich bleibt.

Vollständige Einrichtung: `../docs/28-supabase-einrichtung.md`, Schritt 8.
