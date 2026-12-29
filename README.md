# Portfolio — malte.clz-harz.de

Statische persönliche Portfolio-Website von Malte. Zweck: Bewerbungen, Dokumentation und Weitergabe der Projekte. Sprache: Deutsch.

Die Seite kommt ohne Tracking, ohne Cookies, ohne externe Schriften und ohne CDNs aus. Es gibt keinen Build-Schritt: HTML und CSS liegen fertig im Repository.

## Struktur

```
.
├── index.html                 Startseite mit Kurzvorstellung und Projektkarten
├── kontakt.html               Kontakt, mit Platzhaltern
├── impressum.html             Impressum, mit Platzhaltern
├── 404.html                   Fehlerseite für GitHub Pages
├── projekte/
│   ├── deckel-adapter.html
│   ├── elektronischer-vorschub.html
│   ├── plasmatisch.html
│   ├── zahnrad-designer.html
│   ├── usecrea.html
│   └── schriftspur.html
├── css/style.css              Gestaltung, inkl. Drucklayout (@media print)
├── assets/img/                Ablage für Fotos und Standbilder
├── favicon.svg
├── CNAME                      Custom Domain: malte.clz-harz.de
├── .nojekyll                  GitHub Pages ohne Jekyll
└── .github/workflows/pages.yml
```

Jede Projektseite hat dieselben Abschnitte: Ausgangsproblem, Ziel, Umsetzung/Technik, Ergebnis, Stand & eigene Einschätzung, Medien, Links.

Gelb markierte Kästen mit **TODO** sind bewusst sichtbar. Ausgangsproblem und eigene Einschätzung fehlen im bisherigen Textentwurf und sollen nach einem Interview ergänzt werden. Geplante Punkte (zum Beispiel die INA228-Endlagenerkennung am elektronischen Vorschub) sind als **Geplant** gekennzeichnet.

## Inhalt bearbeiten

1. Texte direkt in der jeweiligen HTML-Datei ändern.
2. Neue Fotos nach `assets/img/` legen und den Platzhalter im Abschnitt **Medien** durch ein `<img>` ersetzen, zum Beispiel:

   ```html
   <img src="../assets/img/deckel-adapter.jpg" alt="WLAN-zu-RS232-Adapter an der Deckel Dialog 11">
   ```

3. Sobald ein Repository öffentlich ist, den TODO-Eintrag unter **Links** durch die echte GitHub-URL ersetzen.
4. Auf `kontakt.html` und `impressum.html` Nachname, Anschrift und E-Mail eintragen. Diese Angaben sind absichtlich nicht erfunden.
5. Lokal prüfen:

   ```bash
   python3 -m http.server 8080
   ```

   Danach `http://localhost:8080` öffnen. Eine Projektseite im Browser drucken bzw. als PDF speichern: das Drucklayout ist auf eine A4-Seite ausgelegt.

Es werden nur Fakten verwendet, die im Projekt stehen. Keine Zahlen, Namen oder Kontaktdaten ergänzen, die nicht bestätigt sind.

## Veröffentlichung mit GitHub Pages

Voraussetzung: Dieses Repository liegt unter `mstu-clz/portfolio` (bzw. unter dem Account, dessen Pages-Host `mstu-clz.github.io` ist).

### 1. GitHub Pages einschalten

Im Repository auf GitHub:

1. **Settings → Pages**
2. Unter **Build and deployment** als Source **GitHub Actions** wählen
3. Nach dem Merge nach `main` den Workflow **GitHub Pages** unter **Actions** abwarten

Der Workflow veröffentlicht den Repository-Inhalt. Die Datei `CNAME` setzt die Custom Domain `malte.clz-harz.de`.

### 2. DNS setzen

Beim DNS-Anbieter der Domain `clz-harz.de` einen CNAME-Eintrag anlegen:

| Typ   | Name / Host | Ziel / Wert            |
|-------|-------------|------------------------|
| CNAME | `malte`     | `mstu-clz.github.io`   |

TTL nach Vorgabe des Anbieters, oft 300–3600 Sekunden. Keinen A-Record für `malte` parallel setzen, solange der CNAME gilt.

### 3. Custom Domain in GitHub prüfen

Unter **Settings → Pages** die Domain `malte.clz-harz.de` eintragen, falls sie nach dem ersten Deploy noch nicht steht. Wenn GitHub die DNS-Prüfung abgeschlossen hat, **Enforce HTTPS** aktivieren.

Die Seite ist danach unter `https://malte.clz-harz.de` erreichbar. Bis DNS und Zertifikat stehen, kann vorübergehend `https://mstu-clz.github.io/portfolio/` funktionieren; maßgeblich ist die Custom Domain.

## Was der Owner selbst tun muss

- GitHub Pages auf **GitHub Actions** stellen
- DNS: CNAME `malte` → `mstu-clz.github.io`
- Custom Domain und HTTPS in den Pages-Einstellungen prüfen
- TODO-Texte, Medien, GitHub-Links, Impressum und Kontakt nachziehen
