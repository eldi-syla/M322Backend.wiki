1. Objektorientiertes Design erstellen
Analyse der Projektidee und Anforderungen
Zu Beginn unseres Projekts haben wir uns bewusst für die Entwicklung eines frei gewählten Backends entschieden. Ziel war es, eine serverseitige Applikation zu entwickeln, welche Benutzer sowie benutzergenerierte Inhalte verwaltet. Dabei standen Aspekte wie klare Datenstrukturen, Erweiterbarkeit und saubere Trennung der Verantwortlichkeiten im Vordergrund.
Wir haben die funktionalen Anforderungen analysiert und daraus abgeleitet, welche fachlichen Konzepte im Backend benötigt werden. Diese Analyse bildete die Grundlage für das objektorientierte Design des Systems.
Ableitung von Klassenkandidaten
Basierend auf der Analyse haben wir zentrale Klassenkandidaten identifiziert. Dazu gehören insbesondere die Klassen User und Comment, welche die Kernfunktionalität unseres Backends abbilden. Ergänzend wurden Service-, Repository- und DTO-Klassen definiert, um die Aufgaben klar zu strukturieren.
Jede Klasse übernimmt eine klar abgegrenzte Verantwortung. So ist die User-Klasse für benutzerspezifische Daten zuständig, während die Comment-Klasse Inhalte repräsentiert, welche von Benutzern erstellt werden. Diese klare Trennung unterstützt die Wartbarkeit und Verständlichkeit des Codes.
Strukturierung und Abstraktion
Zur besseren Strukturierung des Projekts haben wir Abstraktion eingesetzt, indem wir fachliche Logik, Datenzugriff und Schnittstellen voneinander getrennt haben. Dadurch vermeiden wir enge Kopplungen und schaffen eine saubere Grundlage für spätere Erweiterungen des Backends.

2. Objektorientiert modellieren
Modellierung des objektorientierten Modells
Das objektorientierte Modell unseres Backends bildet die fachlichen Konzepte klar ab. Die Beziehungen zwischen Benutzern und Kommentaren wurden bewusst modelliert und fachlich sinnvoll umgesetzt. Dabei haben wir darauf geachtet, dass die Datenstrukturen realitätsnah und konsistent sind.
Berücksichtigung architektonischer Aspekte
Bei der Modellierung haben wir eine klare Schichtenarchitektur umgesetzt. Das Backend ist in Controller-, Service- und Repository-Schicht unterteilt. Diese Struktur ermöglicht eine saubere Trennung der Verantwortlichkeiten und sorgt dafür, dass einzelne Komponenten unabhängig voneinander angepasst werden können.
Kritische Betrachtung des Modells
Während der Umsetzung haben wir unser Modell laufend überprüft und verbessert. Um die interne Struktur des Backends nicht direkt nach aussen freizugeben, setzen wir konsequent Data-Transfer-Objects ein. Dadurch bleibt die API stabil, auch wenn sich interne Implementierungen ändern.

3. Objektorientiert implementieren
Umsetzung der Klassen
Die modellierten Klassen wurden objektorientiert mit Java umgesetzt. Konstruktoren, Methoden und Attribute wurden so definiert, dass sie die jeweilige Verantwortung der Klasse widerspiegeln. Die Implementierung orientiert sich eng am zuvor erstellten Modell.
Delegation und Schichtenprinzip
Ein zentrales Element unseres Backends ist die Delegation von Verantwortlichkeiten. Die Controller sind ausschliesslich für die Verarbeitung von HTTP-Anfragen zuständig. Die Geschäftslogik ist in Service-Klassen ausgelagert, während die Repositories den Datenzugriff übernehmen.
Diese klare Aufteilung verbessert die Lesbarkeit des Codes und erleichtert das Testen einzelner Komponenten.
Interaktion der Objekte
Die Objekte interagieren über klar definierte Methoden miteinander. Die Logik ist nicht zentral gebuendelt, sondern sinnvoll auf die entsprechenden Klassen verteilt. Dadurch entsteht ein gut strukturiertes Zusammenspiel der Objekte.

4. Vererbung und Polymorphie 
Einsatz objektorientierter Konzepte
In unserem Backend nutzen wir objektorientierte Konzepte wie Kapselung und Abstraktion. Die Struktur des Codes ist so aufgebaut, dass Erweiterungen möglich sind und bestehende Funktionalitäten nicht unnötig angepasst werden müssen.
Bewertung der Vererbung und Polymorphie
In der aktuellen Version des Backends wird bewusst auf komplexe Vererbungshierarchien verzichtet, da die vorhandenen fachlichen Konzepte dies nicht zwingend erfordern. Stattdessen liegt der Fokus auf einer klaren und verständlichen Struktur mit eindeutig abgegrenzten Klassen.
5. Qualitätssicherung durch Code-Konventionen und Reviews (E1)
Ziel der Qualitätssicherung
Die Qualitätssicherung dient dazu, die korrekte, stabile und sichere Funktion des Backends systematisch zu überprüfen. Ziel ist es sicherzustellen, dass sowohl erfolgreiche Abläufe als auch Fehler- und Sicherheitsfälle korrekt behandelt werden und das Backend konsistent reagiert.
Die Überprüfung erfolgte durch strukturierte Tests der REST-API, um die Funktionalität nachvollziehbar zu validieren.
Durchführung der Tests
Die Tests wurden manuell über die integrierte Swagger-UI (OpenAPI) durchgeführt. Dabei wurden die einzelnen REST-Endpunkte direkt über die Weboberfläche aufgerufen und mit unterschiedlichen Eingabedaten getestet.
 






Getestet wurden unter anderem:
•	erfolgreiche Requests mit gültigen Daten (z. B. 201 Created bei Benutzerregistrierung)
•	abgesicherte Endpunkte ohne Authentifizierung (401 Unauthorized)
•	korrekte Verarbeitung von Request-Bodys (JSON)
•	korrekte Rückgabe von Response-Daten und HTTP-Headern
6. Software dokumentieren mit Dokumentationswerkzeugen (E2)
Zweck und Einsatz von Dokumentation
Wir haben unser Projekt so dokumentiert, dass wichtige Teile des Codes auch ohne lange Einarbeitung verständlich sind. Dabei ist uns wichtig, dass die Dokumentation nicht nur wiederholt, was der Code bereits offensichtlich zeigt, sondern vor allem das „Warum“ erklärt: Warum gibt es eine bestimmte Struktur? Warum wird DTO statt Entity verwendet? Warum ist Logik in Services ausgelagert?
JavaDoc und kommentierte Schnittstellen
Wir haben gezielt dort dokumentiert, wo es sinnvoll ist, zum Beispiel:
•	bei öffentlichen Methoden in Services (Was macht die Methode? Welche Eingaben erwartet sie? Welche Fehlerfälle sind möglich?)
•	bei Controller-Endpunkten (Zweck des Endpunkts, erwartete Request-Daten, Rückgabe)
•	bei DTOs (Bedeutung einzelner Felder und typische Nutzung)
Dabei achten wir darauf, keine überflüssigen Kommentare zu schreiben. Kommentare werden nur dort eingesetzt, wo sie echten Mehrwert liefern oder Entscheidungen erklären.
Dokumentation als Teil der Wartbarkeit
Durch unsere Dokumentationsweise wird es einfacher:
•	neue Features einzubauen, ohne bestehende Logik zu beschädigen
•	Fehler schneller zu finden, weil die Absicht hinter Methoden klar ist
•	den Code in Zusammenarbeit weiterzuentwickeln, auch wenn Teammitglieder wechseln

7. Exception Handling (X1)
Ziel der Fehlerbehandlung
Ziel unseres Exception Handlings ist es, Fehler im Backend bewusst und kontrolliert zu behandeln. Anstatt unklare Serverfehler oder technische Java-Exceptions an den Client weiterzugeben, sorgen wir dafür, dass Fehler fachlich korrekt erkannt und einheitlich beantwortet werden. Dadurch bleibt das Backend stabil und für Clients verständlich.


Werfen geeigneter Exceptions
Fehler werden in unserem Projekt gezielt in der Service-Schicht erkannt. Dort, wo fachlich ungültige Zustände auftreten, werfen wir bewusst eigene Exceptions. Typische Situationen sind:
•	eine angeforderte Ressource existiert nicht
•	Eingabedaten sind leer oder ungültig
•	es kommt zu logischen Konflikten mit bestehenden Daten
Anstatt null zurückzugeben oder Fehler zu ignorieren, verwenden wir eigene Exception-Klassen wie NotFoundException, BadRequestException oder ConflictException. Dadurch sind Fehlerfälle eindeutig definiert und klar von normalen Programmabläufen getrennt.
Zentrale und einheitliche Fehlerbehandlung
Um eine konsistente Fehlerbehandlung im gesamten Backend sicherzustellen, haben wir eine zentrale Fehlerbehandlung implementiert. Diese fängt alle geworfenen Exceptions an einer zentralen Stelle ab und wandelt sie in einheitliche HTTP-Antworten um.
Jede Fehlermeldung besitzt dieselbe Struktur und enthält:
•	den HTTP-Statuscode
•	eine verständliche Fehlermeldung
•	einen Zeitstempel
Durch diese zentrale Lösung reagieren alle Endpunkte gleich auf Fehler, was die Wartbarkeit des Codes und die Verständlichkeit der API deutlich verbessert.
Trennung von Controller und Fehlerlogik
Die Controller enthalten keine eigene Fehlerlogik mehr. Sie delegieren die Verarbeitung vollständig an die Service-Schicht. Tritt ein Fehler auf, wird dieser automatisch von der zentralen Fehlerbehandlung verarbeitet. Dadurch bleibt der Code übersichtlich und frei von doppelter Fehlerlogik.
Einordnung gemäss Kompetenzstufe
Durch das gezielte Werfen geeigneter Exceptions, die zentrale und einheitliche Fehlerbehandlung sowie die klare Trennung von Geschäftslogik und Fehlerdarstellung erfüllt unser Projekt die Anforderungen der Kompetenzstufe X1E (Erweitert).

<img width="478" height="271" alt="image" src="https://github.com/user-attachments/assets/d2560623-ee6a-4ebf-bf4f-404ba46f8249" />
