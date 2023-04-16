**Inhaltsverzeichnis**

* [Grundlagen](#grundlagen)
* [Projektordnerstruktur](#projektordnerstruktur)
* [Vorkonfigurierte Befehle](#vorkonfigurierte-befehle)
  * [Laborübung-Titel mit HTL-Weiz Logo](#laborübung-titel-mit-htl-weiz-logo)
  * [Liste der verwendeten Komponenten](#liste-der-verwendeten-komponenten)

# Grundlagen

Da diese Vorlage die HTL Weiz-Vorlage _([hampoelz/HTL_LaTeX-Template](https://github.com/hampoelz/HTL_LaTeX-Template/wiki))_ und die technische/wissenschaftliche Vorlage _([hampoelz/LaTeX-Science-Template](https://github.com/hampoelz/LaTeX-Science-Template/wiki))_ kombiniert und nur einige Befehle für den Labor Gebrauch hinzugefügt, wird vorausgesetzt, dass Sie bereits mit den Grundlagen der HTL Weiz-Vorlage und mit der Dokumentation der technischen/wissenschaftlichen Vorlage vertraut sind. Auf dieser Seite werden nur die hinzugefügten Befehle dokumentiert. Die grundlegende Dokumentation der HTL Weiz-Vorlage finden Sie unter [hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung). Die Dokumentation der technischen/wissenschaftlichen Vorlage finden Sie unter [hampoelz/LaTeX-Science-Template/wiki/02-Usage](https://github.com/hampoelz/LaTeX-Science-Template/wiki/02-Usage).

**Hinweis:** Die Dokumentation der Basisvorlage _([hampoelz/LaTeX-Template](https://github.com/hampoelz/LaTeX-Template))_, auf die oft in der technischen/wissenschaftlichen Vorlage verwiesen wird, ist im Grunde gleich wie die Dokumentation der HTL-Vorlage. Abgesehen davon, dass die Dokumentation der Basisvorlage in Englisch und die Dokumentation der HTL-Vorlage in Deutsch verfasst ist.

# Projektordnerstruktur

Die Vorlage verwendet eine gängige Ordnerstruktur, um auch größere Dokumente übersichtlich zu halten. Es wird daher empfohlen, sich an diese Ordnerstruktur zu halten. Dies ist jedoch nicht unbedingt erforderlich. In der folgenden Übersicht sind nur die Ordner und Dateien aufgeführt, welche in dieser Vorlage hinzugefügt wurden. Eine Auflistung und Beschreibung der grundlegenden Ordner und Dateien ist in der HTL-Vorlage zu finden: [hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung#projektordnerstruktur](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung#projektordnerstruktur). Eine Auflistung und Beschreibung weiterer Ordner und Dateien ist in der technischen/wissenschaftlichen Vorlage zu finden: [hampoelz/LaTeX-Science-Template/wiki/02-Usage#project-folder-structure](https://github.com/hampoelz/LaTeX-Science-Template/wiki/02-Usage#project-folder-structure)

```
LaTeX-Document/
 +-- scripts/
 |   +-- htbla-labor.bat       # Stildatei für vorkonfigurierte HTL-Laborbefehle
 |   +-- ...
 +-- ...
```

# Vorkonfigurierte Befehle

## Laborübung-Titel mit HTL-Weiz Logo

Fügen Sie den Laborübung-Titel mit dem HTL-Weiz Logo ein.

- **Verwendung:** `\labtitle{<Titel>}`

**Hinweis:** Wenn Sie einen Titel ohne dem Zusatz "Laborübung" benötigen, sollten Sie den Befehl `\htltitle` der HTL-Vorlage in Betracht ziehen.

## Liste der verwendeten Komponenten

Um einen Überblick über die in einer elektrischen Schaltung verwendeten Komponenten zu geben, kann eine Liste der verwendeten Komponenten in das Dokument eingefügt werden. Diese Liste enthält Informationen zu jeder Komponente, wie z. B. ihre Kategorie, Inventar-Nummer und Bezeichnung. Auf diese Weise können andere Personen den Schaltkreisentwurf präzise nachbilden oder mögliche Probleme erkennen und Änderungen vornehmen.

Zu diesem Zweck stellt die Vorlage die Umgebung `devicelist` und die beiden dort zu verwendenden Befehle `devicecat` und `device` zur Verfügung:

- `devicelist`: Umgebung zur Erstellung von Tabellen, der in dem Projekt verwendeten elektronischen Komponenten.

- `\devicecat{<Geräteart>}{<Geräte Anzahl>}{<Geräte>}`: Erstellt eine Kategorie für Geräte. Dieser Befehl wird innerhalb der `devicelist` Umgebung verwendet. Der Gerätekategorie-Name wird mit dem Parameter `Geräteart` angegeben. Der Parameter `Geräte Anzahl` wird auf die Anzahl der Geräte gesetzt, die Sie zur Kategorie hinzufügen. Die Komponenten werden schließlich im Parameter `Geräte` mit dem Befehl `\device` hinzugefügt.

- `\device{<Inventar-Nummer>}{<Bezeichnung>}`: Definiert eine einzelne Komponente. Dieser Befehl wird innerhalb des Befehls `\devicecat` verwendet. Komponenten-Details werden mit den beiden Parametern `Inventar-Kennung` und `Bezeichnung` angegeben.

Um beispielsweise eine Geräteliste für Widerstands-Dekaden mit drei Einträgen und einer weiteren Gerätekategorie für Multimeter mit zwei Einträgen zu erstellen, können Sie den folgenden Code verwenden:

```tex
\begin{devicelist}
    \devicecat{Widerstands-Dekade}{3}{
        \device{ET-LAB-RD01}{R_{1}}
        \device{ET-LAB-RD02}{R_{2}}
        \device{ET-LAB-RD03}{R_{L}}
    }
    \devicecat{Multimeter}{2}{
        \device{ET-LAB-DM01}{I_{out}}
        \device{ET-LAB-DM02}{U_{out}}
    }
\end{devicelist}
```

Mit diesem Code ergibt sich folgende Tabelle:

![image](https://user-images.githubusercontent.com/28979769/232116804-f1269e61-9ded-4435-ad22-e3e4060e4e17.png)

