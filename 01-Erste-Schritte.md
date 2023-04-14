**Unterstützte Betriebssysteme:**
- [x] [Windows](#windows)
  - [Automatische Einrichtung](#automatische-einrichtung-windows)
  - [Manuelle Einrichtung](#manuelle-einrichtung-windows)
- [x] [Linux](#linux)
  - [Manuelle Einrichtung](#manuelle-einrichtung-linux)

# Windows

## Automatische Einrichtung (Windows)

Dieses Projekt enthält ein Skript, das beim ersten Start die gesamte erforderliche Software installiert und konfiguriert sowie Ihr Dokument basierend auf dieser Vorlage erstellt. Es werden **keine** Administrationsrechte benötigt - somit funktioniert die automatische Einrichtung auch auf Schul-PCs.

**Wichtig:** Falls Sie TeXLive bereits vor April 2023 installiert haben, aktualisieren Sie Ihre Installation auf TeXLive 2023 oder eine neuere Version, oder deinstallieren Sie einfach das alte TeXLive, bevor Sie dieses Installationsskript ausführen.

> _**Hinweis:** Dieses Skript installiert SageMath v9.2, welches im Jahr 2020 veröffentlicht wurde. Da dies die letzte, gut funktionierende SageMath-Version ist, welche auch vorgefertigte Windows-Binärdateien bereitstellt. Wenn Sie eine bestimmte Version von SageMath benötigen, sollten Sie eine manuelle Installation in Erwägung ziehen._

_Je nachdem, welche Programme Sie bereits installiert haben, können **bis zu ~10 GB** heruntergeladen und installiert werden._

Das Skript kann mehrere Male ausgeführt werden, um weitere Dokumente einzurichten.

1. Navigieren Sie zu dem Ordner, in dem Sie ein neues Dokument erstellen möchten _(Hinweis: Das Skript wird dort einen neuen Unterordner für die Dokumentdateien erstellen)_
2. Kopieren Sie den folgenden Befehl, fügen Sie ihn in die Adressleiste des Datei-Explorers oder in eine Eingabeaufforderung ein und drücken Sie die <kbd>Enter</kbd> Taste:

```ps
cmd /v /c "set "NAME=LaTeXDocument" && curl -s https://raw.githubusercontent.com/hampoelz/HTL_Labor-Template/main/scripts/install.bat -o "!NAME!.bat" && ".\!NAME!.bat""
```

Um den Ordner der Dokument-Dateien direkt zu benennen, ersetzen Sie `LaTeXDocument` am Anfang des Befehls durch den gewünschten Namen.

> _Fehlerbehebung:_
> - _Die Installation bleibt bei einem Texlive-Paket stecken: Versuchen Sie, die <kbd>Enter</kbd> Taste zu drücken._
> - _Das erstellen des Dokuments ist nach erfolgreicher Installation nicht möglich: Versuchen Sie, VS Code neu zu starten._

_Im Abschnitt [Benutzung](https://github.com/hampoelz/HTL_Labor-Template/wiki/02-Benutzung) erfahren Sie mehr über die Verwendung dieser Vorlage._

## Manuelle Einrichtung (Windows)

**Erforderliche Software**:

- [git](https://gitforwindows.org/) _≥ v2.22_
- [vs-code](https://code.visualstudio.com/)
- [sagemath](https://www.sagemath.org/) _≥ v9.2_
- eine TeX-Distribution _(zum Beispiel [texlive](https://www.tug.org/texlive/) ≥ 2023 oder [miktex](https://miktex.org/))_
- [latexmk](https://ctan.org/pkg/latexmk/)
- [luatex](https://ctan.org/pkg/luatex)
- [lacheck](https://ctan.org/pkg/lacheck)

> **Es wird nicht empfohlen, MikTeX zu verwenden!** Wenn Sie MikTeX trotzdem benutzen wollen, stellen Sie sicher, dass Sie eine [Perl](https://www.perl.org/)-Distribution _(zum Beispiel [strawberry-perl](https://strawberryperl.com/))_ auf Ihrem System installiert haben.

**Wichtig:** Wenn Sie TeXLive bereits vor April 2023 installiert haben, aktualisieren Sie Ihre Installation auf TeXLive 2023 oder eine neuere Version.

Bei der manuellen Installation von SageMath gibt es einige wichtige Dinge zu beachten:

- Wenn Sie die [vorgefertigten SageMath Windows-Binärdateien](https://github.com/sagemath/sage-windows/releases/tag/0.6.2-9.2) verwenden, beachten Sie bitte, dass die letzte gut funktionierende Version, SageMath v9.2 ist, welche im Jahr 2020 veröffentlicht wurde. Laut der SageMath-Dokumentation wird empfohlen, SageMath über WSL2 zu installieren.

- Wenn Sie sich dafür entscheiden, SageMath über [WSL2](https://learn.microsoft.com/de-de/windows/wsl/install) zu installieren, sollten Sie beachten, dass viele Linux-Distributionen keine aktuellen SageMath-Binärdateien bereitstellen, insbesondere Debian und Ubuntu. **Laut der SageMath-Dokumentation sollten Sie keine Version von Sage verwenden, die älter als 9.2 ist!** Informationen über die Versionen der SageMath-Pakete in verschiedenen Distributionen finden Sie unter [repology.org: sagemath](https://repology.org/project/sagemath/versions).

Unabhängig von der gewählten Installationsmethode müssen Sie ein [wrapper script](https://github.com/hampoelz/LaTeX-Science-Template/blob/main/scripts/sage.bat) zu Ihrer PATH-Umgebungsvariablen hinzufügen, damit Ihr LaTeX-Dokument die SageMath-Installation erkennen kann. Das Skript muss unbedingt den Namen `sage.bat` tragen. Das Skript ist unter folgender Adresse zu finden: [hampoelz/LaTeX-Science-Template/blob/main/scripts/sage.bat](https://github.com/hampoelz/LaTeX-Science-Template/blob/main/scripts/sage.bat)

Außerdem müssen Sie SageTeX auch in Ihrer TeX-Distribution einbinden. Lesen Sie dazu den Abschnitt "Make SageTeX known to TeX" im [SageTeX-Installationshandbuch](https://doc.sagemath.org/html/en/tutorial/sagetex.html#sec-sagetex-install).

Nachdem alles installiert wurde, erstellen Sie Ihr Dokument mit dieser Vorlage:

1. Als erstes müssen Sie einen neuen Ordner erstellen, in dem das Dokument gespeichert wird
2. Initialisieren Sie ein neues Git-Repository in diesem Ordner mit dem Befehl `git init`
3. Führen Sie den folgenden Befehl aus:

```ps
curl -s https://raw.githubusercontent.com/hampoelz/HTL_Labor-Template/main/scripts/update.bat -o ..\update.bat && ..\update.bat && del ..\update.bat
```

Öffnen Sie den Ordner mit VS Code und Sie können mit dem Schreiben loslegen.

_Im Abschnitt [Benutzung](https://github.com/hampoelz/HTL_Labor-Template/wiki/02-Benutzung) erfahren Sie mehr über die Verwendung dieser Vorlage._

# Linux

## Manuelle Einrichtung (Linux)

**Erforderliche Software**:

- [git](https://git-scm.com/) _≥ v2.22_
- [perl](https://www.perl.org/)
- [vs-code](https://code.visualstudio.com/)
- [sagemath](https://www.sagemath.org/) _≥ v9.2_
- [sagetex](https://github.com/sagemath/sagetex)
- [texlive-full](https://www.tug.org/texlive/) _≥ 2023_
- [jq](https://stedolan.github.io/jq/) (nur auf Geräten mit ARM-Architektur erforderlich)

Beachten Sie, dass viele Linux-Distributionen keine aktuellen TeXLive- und SageMath-Binärdateien bereitstellen, insbesondere Debian und Ubuntu. **Laut der SageMath-Dokumentation sollten Sie keine Version von Sage verwenden, die älter als 9.2 ist! Außerdem benötigt die Vorlage mindestens die TexLive-Version 2023!** Informationen über die Versionen der SageMath-Pakete in verschiedenen Distributionen finden Sie unter [repology.org: sagemath](https://repology.org/project/sagemath/versions). Für TeXLive-Pakete sehen Sie unter [repology.org: texlive](https://repology.org/project/texlive/versions) nach.

Es wird daher empfohlen, eine ArchLinux-basierte Distribution zu verwenden, da dort die aktuellsten Pakete verfügbar sind:

```bash
# git, perl, jq, texlive, sagemath und sagetex installieren
sudo pacman -S git perl jq texlive-most texlive-latexextra texlive-bibtexextra biber sagemath sagetex

# vs-code installieren
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/visual-studio-code-bin.git
cd visual-studio-code-bin
makepkg -si
```

> **⚠️ Warnung:** Wenn Sie eine Debian-basierte Distribution verwenden, benötigt das Paket `texlive-full` ca. 6GB an Speicherplatz. Sie können ca. 3GB einsparen, wenn Sie texlive ohne Dokumentationen, Sprachpakete und CJK-Pakete installieren. Eine entsprechende Anleitung dazu finden Sie unter https://gist.github.com/shivams/0e62b79aaef345560c11aa1862b7029c

Nachdem alles installiert wurde, können Sie nun Ihr Dokument mit dieser Vorlage einrichten:

1. Erstellen Sie einen Ordner
2. Initialisieren Sie ein neues Git-Repository in diesem Ordner
3. Führen Sie den folgenden Befehl aus:

```bash
curl -s https://raw.githubusercontent.com/hampoelz/HTL_Labor-Template/main/scripts/update.sh -o ../update.sh && bash ../update.sh && rm ../update.sh
```

Öffnen Sie den Ordner mit VS Code und Sie können mit dem Schreiben loslegen.

_Im Abschnitt [Benutzung](https://github.com/hampoelz/HTL_Labor-Template/wiki/02-Benutzung) erfahren Sie mehr über die Verwendung dieser Vorlage._