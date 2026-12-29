# Tivi-LGPL-Compliance

Hier findest du die VLC-Bibliotheksquellen für TiviMac und TiviOS. Mit dem separat erhältlichen Relink-Paket kannst du eine kompatible eigene Version der Bibliothek mit der App verbinden.

## Bibliotheksquellen

Wähle die Bibliotheksversion, die in den Lizenzhinweisen deiner App steht. Lade das Quellarchiv und die Prüfsumme aus derselben Zeile herunter.

| Bibliotheksbuild | Quellarchiv mit Patches und Bauanleitung | Prüfsumme |
| --- | --- | --- |
| [VLCKit 3.7.5 · Build 2](https://github.com/zahid-58/Tivi-LGPL-Compliance/releases/tag/vlc-3.7.5-2) | [VLC-Sources-3.7.5-2.tar](https://github.com/zahid-58/Tivi-LGPL-Compliance/releases/download/vlc-3.7.5-2/VLC-Sources-3.7.5-2.tar) | [SHA256SUMS](https://github.com/zahid-58/Tivi-LGPL-Compliance/releases/download/vlc-3.7.5-2/SHA256SUMS) |
| [VLCKit 3.7.5 · Build 1](https://github.com/zahid-58/Tivi-LGPL-Compliance/releases/tag/vlc-3.7.5-1) | [VLC-Sources-3.7.5-1.tar](https://github.com/zahid-58/Tivi-LGPL-Compliance/releases/download/vlc-3.7.5-1/VLC-Sources-3.7.5-1.tar) | [SHA256SUMS](https://github.com/zahid-58/Tivi-LGPL-Compliance/releases/download/vlc-3.7.5-1/SHA256SUMS) |

Build 2 enthält ein Datenschutzmanifest für das Framework. Der VLC-Dateizugriff prüft mit `kCFURLVolumeIsLocalKey`, ob ein Datenträger lokal ist. Die Änderung steht in `volume-locality.patch`.

Die automatisch erzeugten GitHub-Archive „Source code“ enthalten nur die Dateien dieses Repositorys. TiviOS 2.6 (Build 33) verwendet eine andere Bibliotheksversion.

## Relink-Paket anfordern

**Schriftliches Angebot nach § 6c der GNU LGPL 2.1**

Wenn du TiviMac oder TiviOS erhalten hast, stellen wir dir auf Anfrage kostenlos die vollständigen, maschinenlesbaren Quellen der verwendeten LGPL-Bibliotheken einschließlich unserer Änderungen sowie die passenden Objektdateien der App, Ressourcen, Skripte und Anleitungen bereit. Damit kannst du die Bibliotheken ändern und die App mit ihnen neu verlinken.

Dieses Angebot gilt für mindestens drei Jahre ab Erhalt deiner App-Kopie. Bitte nenne in deiner E-Mail die App, Version und Buildnummer.

Schreibe an [muzafistudio@gmail.com](mailto:muzafistudio@gmail.com).

## Pakete verwenden

1. Lade das Quellarchiv und die Prüfsumme herunter. Führe im Downloadordner auf dem Mac `shasum -a 256 -c SHA256SUMS` aus. Prüfe, dass für das Quellarchiv `OK` erscheint. Vergleiche die Prüfsumme deines Relink-Pakets mit der Auskunft zu deiner Anfrage.
2. Entpacke die beiden Archive. Im entpackten Quellordner erläutert `README.md` die Voraussetzungen, die Patches und eigene Änderungen über `VLC_EDIT_SOURCES`. Der Build benötigt einen Apple-Silicon-Mac mit Xcode und weiteren dort genannten Werkzeugen.
3. Führe im Quellordner `bash build.sh mac` für TiviMac oder `bash build.sh ios` für TiviOS aus.
4. Öffne den entpackten Relink-Ordner und lies `README.txt`. Rufe dort `bash relink.sh /absoluter/Pfad/VLCKit.xcframework` für TiviMac oder `bash relink.sh /absoluter/Pfad/MobileVLCKit.xcframework` für TiviOS auf. Das Ergebnis liegt im neuen Ordner `Relink.*`.
5. Die lokale Testsignatur erlaubt eine strukturelle Prüfung. Für die Installation auf einem iPhone benötigst du deine eigene gültige Apple-Signatur und ein passendes Provisioning-Profil.

## Quellen und Lizenzen

Der Bibliotheksbuild basiert auf [VLCKit](https://github.com/videolan/vlckit/tree/a213fd113c5c014556b40765966e77d439f0ddf9), [VLC](https://github.com/videolan/vlc/tree/6de05adcbaf2e8b85fe86aad4169393098628119) und [FFmpeg](https://ffmpeg.org/legal.html). Das Quellpaket enthält die zugehörigen Bibliotheksquellen, Änderungen, Build-Skripte und Modullisten. [sources.lock](sources.lock) nennt die Ausgangsarchive mit SHA-256 und Bezugsadresse.

- [GNU Lesser General Public License 2.1](LICENSES/LGPL-2.1.txt)
- [Weitere Lizenz- und Urheberrechtshinweise](LICENSES/ThirdPartyNotices.txt)

Die Lizenz der jeweiligen Komponente gilt für diese Komponente. Die Relink-Pakete enthalten Objektdateien, Ressourcen und ein Linkskript. Änderungen des kombinierten Werks für den eigenen Gebrauch und Reverse Engineering zur Fehlersuche bei diesen Änderungen sind gemäß Abschnitt 6 der LGPL 2.1 gestattet. Der Anwendungscode bleibt proprietär. Rechte an den Bibliotheken bleiben unberührt.
