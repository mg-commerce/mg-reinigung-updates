# MG Reinigungsmanager – Updates

Öffentliche Versionsdatei für den **MG Reinigungsmanager** von MG Commerce.
Das Programm fragt einmal am Tag nur `mg_reinigungsmanager_version.json` ab – es werden keine Daten übertragen.

## Neue Version veröffentlichen

1. Setup bauen (`kundenpaket_bauen.bat`, dann `setup_script.iss` mit Inno Setup).
2. `Setup_Ausgabe\MG_Reinigungsmanager_Setup.exe` hierher nach `setups\` kopieren und umbenennen in
   `MG_Reinigungsmanager_Setup_vX.Y.Z.exe`.
3. In `mg_reinigungsmanager_version.json` oben in `verlauf` einen Eintrag ergänzen und `version`, `datum` und
   `download` anpassen.
4. In GitHub Desktop committen und „Push origin“.

Hier liegen nur Setups und die Versionsdatei – **keine** Daten, Schlüssel oder das Lizenz-Tool.

MG Commerce · Inh. Manuela Geisler · Weissach im Tal
