# Moodle Migration Docker

Moodle 3.10 zu Moodle 4.5 Migration via Docker Compose.

## Voraussetzungen
- Docker und Docker Compose installiert
- Ubuntu VM

## Starten
1. `.env` Datei erstellen (siehe `.env.example`)
2. `docker compose up -d`
3. Datenbank importieren (siehe Dokumentation)
4. `docker exec moodle-app php /var/www/html/admin/cli/upgrade.php --non-interactive`
5. Moodle erreichbar unter: http://localhost

## Altsystem
Erreichbar unter: http://localhost:8080
