# Repository-Initialisierung
Zielname (Vorschlag): `unclp/seo-optimization-assistant`. Neues, isoliertes Repository. Das öffentliche GitHub-Repository wurde am 27.12.2026 unter https://github.com/unclp/seo-optimization-assistant angelegt. Die Initialisierungsschritte sind eine Wiederherstellungsanleitung für eine neue leere Kopie; im bestehenden Repository nicht erneut ausführen.

## Empfohlener Weg
1. Neues Repository unter https://github.com/new erstellen; Name `seo-optimization-assistant`, Beschreibung: "Local Excel-based technical SEO optimization assistant — evidence-led, privacy-first, no-cost project." Öffentlich oder zunächst privat. Keine bestehende Website überschreiben. Keine README/.gitignore/Lizenz automatisch erzeugen (Seed enthält sie bzw. Lizenzentscheidung ausstehend).
2. ZIP lokal entpacken; Terminal im Ordner `seo-optimization-assistant` öffnen. Vor Push prüfen, dass keine internen/privaten Dateien, Credentials, Reportdaten oder Drittrechte enthalten sind. Bei öffentlich geplantem Source kläre Lizenz und Rechte; öffentlich bedeutet nicht automatisch Open Source. Initiale Spezifikation kann nach eigener Prüfung öffentlich übernommen werden.
3. Authentifizierung über offizielle GitHub-Anmeldung/CLI am eigenen Rechner, niemals Zugangstoken ins Chat- oder Repository-Log schreiben.
4. Nur falls Repo leer und lokal kein Git-Repository vorhanden:
```bash
git init -b main
git add .
git status --short
git diff --cached --stat
git commit -m "Initialize XG-2026-001 development contract"
git remote add origin https://github.com/unclp/seo-optimization-assistant.git
git push -u origin main
```
Benutzername und Repo-Name an der tatsächlichen Repository-URL verifizieren; bei bestehendem Remote oder abweichenden Inhalten nicht überschreiben, erst vergleichen. Git-Autor lokal nach eigener Identität konfigurieren. Öffentlicher Release bleibt gesperrt.
5. Neues Repository in Codex öffnen, MASTER_WORK_ORDER.md nach dem Startprompt ausführen.

## Alternativ: vorhandenen lokalen Git-Commit aus Bundle übernehmen
Das separat bereitgestellte Git-Bundle lässt sich lokal mit `git clone SEO_Optimization_Assistant_Repository_v2.0.bundle seo-optimization-assistant` klonen. Danach im Ordner die lokale Bundle-Origin mit `git remote set-url origin https://github.com/unclp/seo-optimization-assistant.git` auf das verifizierte neue, leere Repository umstellen und `git push -u origin main` ausführen. Kein erneutes `git init` nötig.

## Alternativ (GitHub CLI)
Wenn `gh` lokal vorhanden und angemeldet ist und der Name frei ist:
```bash
gh repo create unclp/seo-optimization-assistant --private --description "Local Excel-based technical SEO optimization assistant"
```
Anschließend oben den geprüften Seed pushen. Sichtbarkeit erst nach Rechte-/Secrets-Prüfung ändern; keine kostenpflichtigen Optionen. Codex darf diese Schritte in der eigenen autorisierten Umgebung durchführen, sofern Konto/Berechtigungen und Freigabe klar sind. Bei fehlender Repo-Erstellungsberechtigung eskalieren statt ein vorhandenes Repo zu verwenden.
