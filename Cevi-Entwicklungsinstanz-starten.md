Untenstehende Prozedur wurde am 06.01.2025 mit ArchLinux erfolgreich ausgeführt und ist für das Cevi.DB Release vom 01.10.2024 (V2.3.7, wurde verspätet geliefert) ausgelegt.

![image](https://github.com/user-attachments/assets/ff102839-170d-4100-aa04-32a68509d17e)


# Vorbereiten

Prüfen ob die Datei /etc/timezone existiert. Falls nicht kann diese so angelegt werden:
```echo 'Europe/Zurich' | sudo tee /etc/timezone > /dev/null```

Nachfolgende Schritte laden den Hauptcode von Hitobito, die Erweiterungen der Jugendverbände und die Erweiterungen der Cevi herunter und bereitet die notwendigen Docker Volumes vor. Im aktuellen Ordner wird ein neues Verzeichnis development erstellt.

```
git clone https://github.com/hitobito/development.git
cd development
git reset --hard 70685e9
(cd app && git clone --branch 2.3.7 https://github.com/hitobito/hitobito.git)
(cd app && git clone --branch 2.3.7 https://github.com/hitobito/hitobito_youth.git)
(cd app && git clone --branch 2.3.7 https://github.com/hitobito/hitobito_cevi.git)
docker volume remove hitobito_bundle
docker volume remove hitobito_yarn_cache
docker volume create hitobito_bundle
docker volume create hitobito_yarn_cache
```

# Erster Start

```
docker compose pull   # lädt alle Container herunter
docker compose up -d  # startet die Container im Hintergrund
docker-compose logs --follow rails # verfolgt den Startprozess
```
Der Start dauert mehrere Minuten. Es werden unter anderem Ruby Gems installiert, DB Migrationen ausgeführt. Der Start ist fertig wenn ```Listening on http://0.0.0.0:3000```steht.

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