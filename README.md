# gotenberg-de

[Gotenberg](https://gotenberg.dev) mit deutschen Locales und deutschen LibreOffice-Sprachpaketen. Erzeugt die PDF-Berichte von my8data.

## Betrieb

- Image: `ghcr.io/rolandschnurr/gotenberg-de` (privat)
- Läuft als Coolify-Dienst auf dem my8data-Server, nur im internen Docker-Netz erreichbar.
- my8data spricht den Dienst über `GOTENBERG_URL=http://gotenberg-ggo088o4o4owo0wcogsc00w0:3000` mit Basic Auth an.

## Aktualisieren

1. Gotenberg-Version im `Dockerfile` anheben.
2. Auf dem my8data-Server bauen und hochladen (dort ist die ghcr-Anmeldung hinterlegt):

   ```bash
   docker build -t ghcr.io/rolandschnurr/gotenberg-de:<version> -t ghcr.io/rolandschnurr/gotenberg-de:latest .
   docker push ghcr.io/rolandschnurr/gotenberg-de:<version>
   docker push ghcr.io/rolandschnurr/gotenberg-de:latest
   ```

   Kommt nur ein neues Chromium aus Debian und keine neue Gotenberg-Version, bleibt Schritt 1 weg: `CHROMIUM_MIN` im `Dockerfile` auf die Fassung mit dem Fix setzen und mit dem Tag `<version>-r<n>` bauen (Beispiel `8.40.0-r2`). Der Neubau hebt dabei alle Debian-Pakete aus trixie und trixie-security mit an (`apt-get upgrade`).

3. Vorher prüfen: HTML-Bericht und Excel-Bericht mit altem und neuem Image wandeln und vergleichen.
4. Der Coolify-Dienst zeigt fest auf eine Version. Image-Tag in Coolify umstellen (in der Coolify-DB stehen `service_applications.image` sowie `services.docker_compose_raw` und `services.docker_compose`), dann den Dienst über Coolify neu starten. Er bleibt so in den Netzen `coolify` und `ggo088o4o4owo0wcogsc00w0`.
5. Danach aus dem my8data-Web-Container `/version`, eine HTML- und eine Excel-Wandlung mit Basic Auth prüfen.

## Verlauf

| Datum | Gotenberg | Anlass |
|---|---|---|
| 30.09.2025 | 8.23.0 | erste Version (Chromium 139, LibreOffice 25.2) |
| 02.11.2026 | 8.39.0 | Sicherheitsupdate: 9 ausgenutzte Chromium-Lücken (CISA KEV), Brotli CVE-2026-111497 |
| 08.11.2026 | 8.40.0 | Sicherheitsupdate Chromium 156.0.8078.79, LibreOffice 26.8.2. Letztes Release von Gotenberg 8. Geprüft: 2 HTML- und 8 Excel-Wandlungen alt gegen neu, Seitenzahl, Format und Text identisch |
| 24.11.2026 | 8.40.0-r1 | Sicherheitsupdate Chromium 156.0.8078.108 aus trixie-security (CVE-2026-125350, CISA KEV). Gotenberg bleibt 8.40.0, LibreOffice 26.8.2 unverändert. Geprüft: 3 HTML- und 8 Excel-Wandlungen alt gegen neu, Seitenzahl, Format und Text identisch |
| 30.11.2026 | 8.40.0-r2 | Sicherheitsupdate Chromium 156.0.8078.114 aus trixie-security (CVE-2026-134401, kritisch, Ausbruch aus der Sandbox). Gotenberg bleibt 8.40.0. LibreOffice kam beim Neubau über trixie-backports von 26.8.2.2 auf 26.8.3.1 mit. Geprüft: 3 HTML- und 8 Excel-Wandlungen alt gegen neu, Seitenzahl, Format und Text identisch |
| 06.12.2026 | 8.40.0-r3 | Sicherheitsupdate Chromium 156.0.8078.129 aus trixie-security (CVE-2026-121229, kritisch, Speicherfehler in ANGLE). Ab jetzt hebt der Neubau alle Debian-Pakete an: openssl 3.5.10, krb5, gpgme, zlib1g, curl 8.23.0. Gotenberg bleibt 8.40.0, LibreOffice 26.8.3.1 unverändert. Geprüft: 3 HTML- und 8 Excel-Wandlungen alt gegen neu, Seitenzahl, Format und Text identisch |
| 11.12.2026 | 8.40.0-r4 | Sicherheitsupdate Chromium 156.0.8078.149 aus trixie-security (CVE-2026-141830, CVE-2026-147890, CVE-2026-147911, CVE-2026-147989, alle kritisch, zwei davon Codeausführung außerhalb der Sandbox). Dazu dbus 1.16.6 und libc 2.41-12+deb13u6. Gotenberg bleibt 8.40.0, LibreOffice 26.8.3.1 unverändert. Geprüft: 3 HTML- und 8 Excel-Wandlungen alt gegen neu, Seitenzahl, Format und Text identisch |
| 23.12.2026 | 8.40.0-r5 | Sicherheitsupdate Chromium 156.0.8078.159 aus trixie-security (CVE-2026-155242, CVE-2026-153232, CVE-2026-153128, CVE-2026-121035, CVE-2026-121185, CVE-2026-121189, alle kritisch). Dazu libgstreamer-plugins-base und passwd. Gotenberg bleibt 8.40.0, LibreOffice unverändert. Geprüft: 3 HTML- und 8 Excel-Wandlungen alt gegen neu, Seitenzahl, Format und Text identisch |
| 02.01.2027 | 8.40.0-r6 | Sicherheitsupdate exiftool 13.25+dfsg-1+deb13u1 aus trixie-security (CVE-2026-151084, kritisch, Codeausführung über Bild-Metadaten). LibreOffice kam über trixie-backports von 26.8.3.1 auf 26.8.4.1 mit. Gotenberg bleibt 8.40.0, Chromium 156.0.8078.159 unverändert. Geprüft: 3 HTML- und 8 Excel-Wandlungen alt gegen neu, Seitenzahl, Format und Text identisch, alle Seiten auch als Bild |
