# Tivi-LGPL-Compliance

Hier findest du die Bibliotheksquellen und die passenden Relink-Pakete für TiviMac und TiviOS. Damit kannst du eine kompatible eigene Version von VLCKit bauen und mit dem kompilierten Anwendungscode verbinden.

## Downloads

Öffne das [Release für VLCKit 3.7.5 · Bibliotheksbuild 1](https://github.com/zahid-58/Tivi-LGPL-Compliance/releases/tag/vlc-3.7.5-1). Lade das gemeinsame Quellpaket und die Datei für **deine App, Version und Buildnummer** herunter.

| Paket | Datei |
| --- | --- |
| Bibliotheken für beide Apps | [VLC-Sources-3.7.5-1.tar](https://github.com/zahid-58/Tivi-LGPL-Compliance/releases/download/vlc-3.7.5-1/VLC-Sources-3.7.5-1.tar) |
| TiviMac 2.1 · Build 2 · Apple Silicon und Intel | [TiviMac-Relink-2.1-2.tar.gz](https://github.com/zahid-58/Tivi-LGPL-Compliance/releases/download/vlc-3.7.5-1/TiviMac-Relink-2.1-2.tar.gz) |
| TiviOS 2.6 · Build 34 · iPhone | [TiviOS-Relink-2.6-34.tar.gz](https://github.com/zahid-58/Tivi-LGPL-Compliance/releases/download/vlc-3.7.5-1/TiviOS-Relink-2.6-34.tar.gz) |
| Prüfsummen | [SHA256SUMS](https://github.com/zahid-58/Tivi-LGPL-Compliance/releases/download/vlc-3.7.5-1/SHA256SUMS) |

Das TiviOS-Paket gehört ausschließlich zu Build 34. Die ältere Ausgabe mit Buildnummer 33 verwendet eine andere Bibliothek. Die automatisch erzeugten GitHub-Archive „Source code“ enthalten nur die Dateien dieses Repositorys. Die vollständigen Bibliotheksquellen liegen in **VLC-Sources-3.7.5-1.tar**.

## Pakete verwenden

1. Lade auch die Prüfsummen herunter. Führe im Downloadordner auf dem Mac `shasum -a 256 -c SHA256SUMS --ignore-missing` aus. Kontrolliere, dass für beide heruntergeladenen Archive `OK` erscheint.
2. Entpacke die beiden Archive. Im Ordner `VLC-Sources-3.7.5-1` erläutert `README.md` die Voraussetzungen, die Patches und eigene Änderungen über `VLC_EDIT_SOURCES`. Der Build benötigt einen Apple-Silicon-Mac mit Xcode und weiteren dort genannten Werkzeugen.
3. Führe im Quellordner `bash build.sh mac` für TiviMac oder `bash build.sh ios` für TiviOS aus.
4. Öffne den entpackten Relink-Ordner und lies `README.txt`. Rufe dort `bash relink.sh /absoluter/Pfad/VLCKit.xcframework` für TiviMac oder `bash relink.sh /absoluter/Pfad/MobileVLCKit.xcframework` für TiviOS auf. Das Ergebnis liegt im neuen Ordner `Relink.*`.
5. Die lokale Testsignatur erlaubt eine strukturelle Prüfung. Für die Installation auf einem iPhone benötigst du deine eigene gültige Apple-Signatur und ein passendes Provisioning-Profil.

## Quellen und Lizenzen

Der Bibliotheksbuild basiert auf [VLCKit](https://github.com/videolan/vlckit/tree/a213fd113c5c014556b40765966e77d439f0ddf9), [VLC](https://github.com/videolan/vlc/tree/6de05adcbaf2e8b85fe86aad4169393098628119) und [FFmpeg](https://ffmpeg.org/legal.html). Das Quellpaket enthält die zugehörigen Bibliotheksquellen, Änderungen, Build-Skripte und Modullisten. [sources.lock](sources.lock) nennt die Ausgangsarchive mit SHA-256 und Bezugsadresse.

- [GNU Lesser General Public License 2.1](LICENSES/LGPL-2.1.txt)
- [Weitere Lizenz- und Urheberrechtshinweise](LICENSES/ThirdPartyNotices.txt)

Die Lizenz der jeweiligen Komponente gilt für diese Komponente. Die Relink-Pakete enthalten Objektdateien, Ressourcen und ein Linkskript. Änderungen des kombinierten Werks für den eigenen Gebrauch und Reverse Engineering zur Fehlersuche bei diesen Änderungen sind gemäß Abschnitt 6 der LGPL 2.1 gestattet. Der Anwendungscode bleibt proprietär. Rechte an den Bibliotheken bleiben unberührt.
