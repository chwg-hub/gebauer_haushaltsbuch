# Haushaltsbuch

## Einrichten
1. Öffentliches Repo `haushaltsbuch` anlegen und `index.html`, `manifest.webmanifest`, `icon.png`, `README.md` hochladen.
2. Unter Settings > Pages „Deploy from a branch“, Branch `main`, Ordner `/ (root)` wählen.
3. Privates Repo `haushaltsbuch-daten` anlegen, dabei „Add a README“ anhaken. `data.json` entsteht beim ersten Speichern.
4. GitHub > Settings > Developer settings > Fine-grained tokens: neuen Token erstellen, „Only select repositories“ = `haushaltsbuch-daten`, Berechtigung „Contents: Read and write“.
5. Die Pages-Adresse auf dem iPhone in Safari öffnen, Teilen > Zum Home-Bildschirm.
6. Die App vom Home-Bildschirm starten und dort `dein-name/haushaltsbuch-daten` und den Token eintragen. Auf dem Laptop genauso.

## Gut zu wissen
- Der Token liegt im Browser des Geräts. Alle Pages-Seiten unter demselben GitHub-Konto teilen sich diesen Speicher, also dort keinen fremden Code veröffentlichen.
- Gerät verloren: Token auf GitHub widerrufen und einen neuen erstellen.
- Die App braucht eine Internetverbindung.
- Ältere Stände stehen in der Commit-Historie des Daten-Repos.
