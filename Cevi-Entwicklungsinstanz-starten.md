Untenstehende Prozedur wurde am 07.04.2026 mit ArchLinux erfolgreich ausgeführt und ist für das Cevi.DB Release vom 07.04.2026 (V2.9.0) ausgelegt.

<img width="199" height="118" alt="image" src="https://github.com/user-attachments/assets/4384f6ee-2d04-4455-bb8d-7155520feb68" />

# Vorbereiten

Prüfen ob die Datei /etc/timezone existiert. Falls nicht kann diese so angelegt werden:
```echo 'Europe/Zurich' | sudo tee /etc/timezone > /dev/null```

Nachfolgende Schritte laden den Hauptcode von Hitobito, die Erweiterungen der Jugendverbände und die Erweiterungen der Cevi herunter und bereitet die notwendigen Docker Volumes vor. Im aktuellen Ordner wird ein neues Verzeichnis development erstellt.

```
git clone https://github.com/hitobito/development.git
cd development
git reset --hard 6b3ea5dcb00e2e8e33fa7bd5f7c66c5f8c50e34e
(cd app && git clone --branch 2.9.0 https://github.com/hitobito/hitobito.git)
(cd app && git clone --branch 2.9.0 https://github.com/hitobito/hitobito_youth.git)
(cd app && git clone --branch 2.9.0 https://github.com/hitobito/hitobito_cevi.git)
docker volume remove hitobito_bundle
docker volume remove hitobito_yarn_cache
docker volume create hitobito_bundle
docker volume create hitobito_yarn_cache
```

# Erster Start

```
docker compose down --volumes # allfällige frühere Volumes entfernen (development_postgres und development_seed)
docker compose pull
```

Damit es beim Start keinen Fehler wegen einem fehlenden Gemfile.lock gibt
```
sed -i '/- \.\/docker\/rails\/Gemfile\.lock:\/usr\/src\/app\/hitobito\/Gemfile\.lock/d' docker-compose.yml
```

Im Hintergrund starten (der Rails Container blockiert jedoch bis dieser komplett gestartet ist)
```
docker compose up -d
```

Anstatt ohne Output zu warten kann in einem neuen Terminal der Prozess verfolgt werden
```
docker compose logs --follow rails
```

Der Start dauert mehrere Minuten. Es werden unter anderem Ruby Gems installiert, DB Migrationen ausgeführt. Der Start ist fertig wenn ```Listening on http://0.0.0.0:3000``` steht und alle 5 Sekunden der /healthz Endpunkt aufgerufen wird.

# Zugriff auf die Applikation

Hinweis: Es werden keine Mails "versendet". Diese landen alle in der Mailtrap.

* [Webapplikation](http://localhost:3000/). Benutzer: hitobito-cevi@puzzle.ch mit dem Passwort hito42bito
* [Mailtrap](http://localhost:1080/)

# Umgebung herunterfahren

```
docker compose stop
```

# Umgebung wieder hochfahren

```
docker compose up -d
docker-compose logs --follow rails
```
Wiederholte Starts sollten nur noch wenige Sekunden dauern.

Quelle: [Hitobito Development](https://github.com/hitobito/development)