# Vorbereiten

Lädt den Hauptcode von Hitobito, die Erweiterungen der Jugendverbände und die Erweiterungen der Cevi herunter.

```
git clone https://github.com/hitobito/development.git
cd development
(cd app && git clone https://github.com/hitobito/hitobito.git)
(cd app && git clone https://github.com/hitobito/hitobito_youth.git)
(cd app && git clone https://github.com/hitobito/hitobito_cevi.git)

docker volume remove hitobito_bundle
docker volume remove hitobito_yarn_cache
docker volume create hitobito_bundle
docker volume create hitobito_yarn_cache
```

Prüfen ob die Datei /etc/timezone existiert. Falls nicht kann diese so angelegt werden:
```echo 'Europe/Zurich' | sudo tee /etc/timezone > /dev/null```

# Start

```
docker compose pull   # lädt alle Container herunter
docker compose up -d  # startet die Container im Hintergrund
```

Startprozess verfolgen:
```
sudo docker-compose logs --follow rails
```

# Zugriff auf die Applikation

Hinweis: Es werden keine Mails "versendet". Diese landen alle in der Mailtrap.

* [Webapplikation](http://localhost:3000/). Benutzer: hitobito@puzzle.ch oder hitobito-cevi@puzzle.ch mit dem Passwort hito42bito
* [Mailtrap](http://localhost:1080/)

# Herunterfahren und Cleanup

```
docker compose down
docker volume remove hitobito_bundle
docker volume remove hitobito_yarn_cache
```

Quelle: [Hitobito Development](https://github.com/hitobito/development)