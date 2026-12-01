# Eigene Apps – Umbrel Community App Store

Eigener App-Store für umbrelOS. In umbrelOS eintragen unter
**App Store → ⋯ → Community App Stores** mit der URL dieses Git-Repos.

## Aufbau

```
umbrel-app-store.yml        # Store-ID "eigen" – jede App-ID muss mit "eigen-" beginnen
eigen-<name>/
  umbrel-app.yml            # Manifest (id, name, version, port, …)
  docker-compose.yml        # Dienste; app_proxy zeigt auf <app-id>_<service>_1
```

## Neue App hinzufügen

1. Ordner `eigen-<name>` anlegen, Manifest und Compose aus `eigen-hallo` kopieren.
2. In `umbrel-app.yml`: `id`, `name`, `version`, `tagline`, `description` und einen
   freien `port` setzen (belegt: 3187 PaketRadar, 3190 Hallo, 8091 DartVision).
3. In `docker-compose.yml`: `APP_HOST: eigen-<name>_<service>_1` und `APP_PORT`
   auf den internen Port des Containers setzen.
4. Persistente Daten über `${APP_DATA_DIR}/data:/data` einbinden.
5. Committen und pushen. In umbrelOS den Store aktualisieren und die App installieren.
6. Bei Updates `version` erhöhen, sonst bietet umbrelOS kein Update an.
