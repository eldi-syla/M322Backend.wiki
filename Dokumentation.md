# 1. Objektorientiertes Design erstellen

## Analyse der Projektidee und Anforderungen
Zu Beginn unseres Projekts haben wir uns bewusst für die Entwicklung eines frei gewählten Backends entschieden. Ziel war es, eine serverseitige Applikation zu entwickeln, welche Benutzer sowie benutzergenerierte Inhalte verwaltet. Dabei standen Aspekte wie klare Datenstrukturen, Erweiterbarkeit und saubere Trennung der Verantwortlichkeiten im Vordergrund.
Wir haben die funktionalen Anforderungen analysiert und daraus abgeleitet, welche fachlichen Konzepte im Backend benötigt werden. Diese Analyse bildete die Grundlage für das objektorientierte Design des Systems.

## Ableitung von Klassenkandidaten
Basierend auf der Analyse haben wir zentrale Klassenkandidaten identifiziert. Dazu gehören insbesondere die Klassen User und Comment, welche die Kernfunktionalität unseres Backends abbilden. Ergänzend wurden Service-, Repository- und DTO-Klassen definiert, um die Aufgaben klar zu strukturieren.
Jede Klasse übernimmt eine klar abgegrenzte Verantwortung. So ist die User-Klasse für benutzerspezifische Daten zuständig, während die Comment-Klasse Inhalte repräsentiert, welche von Benutzern erstellt werden. Diese klare Trennung unterstützt die Wartbarkeit und Verständlichkeit des Codes.

## Strukturierung und Abstraktion
Zur besseren Strukturierung des Projekts haben wir Abstraktion eingesetzt, indem wir fachliche Logik, Datenzugriff und Schnittstellen voneinander getrennt haben. Dadurch vermeiden wir enge Kopplungen und schaffen eine saubere Grundlage für spätere Erweiterungen des Backends.

# 2. Objektorientiert modellieren

## Modellierung des objektorientierten Modells
Das objektorientierte Modell unseres Backends bildet die fachlichen Konzepte klar ab. Die Beziehungen zwischen Benutzern und Kommentaren wurden bewusst modelliert und fachlich sinnvoll umgesetzt. Dabei haben wir darauf geachtet, dass die Datenstrukturen realitätsnah und konsistent sind.

## Berücksichtigung architektonischer Aspekte
Bei der Modellierung haben wir eine klare Schichtenarchitektur umgesetzt. Das Backend ist in Controller-, Service- und Repository-Schicht unterteilt. Diese Struktur ermöglicht eine saubere Trennung der Verantwortlichkeiten und sorgt dafür, dass einzelne Komponenten unabhängig voneinander angepasst werden können.

## Kritische Betrachtung des Modells
Während der Umsetzung haben wir unser Modell laufend überprüft und verbessert. Um die interne Struktur des Backends nicht direkt nach aussen freizugeben, setzen wir konsequent Data-Transfer-Objects ein. Dadurch bleibt die API stabil, auch wenn sich interne Implementierungen ändern.

# 3. Objektorientiert implementieren

## Umsetzung der Klassen
Die modellierten Klassen wurden objektorientiert mit Java umgesetzt. Konstruktoren, Methoden und Attribute wurden so definiert, dass sie die jeweilige Verantwortung der Klasse widerspiegeln. Die Implementierung orientiert sich eng am zuvor erstellten Modell.

## Delegation und Schichtenprinzip
Ein zentrales Element unseres Backends ist die Delegation von Verantwortlichkeiten. Die Controller sind ausschliesslich für die Verarbeitung von HTTP-Anfragen zuständig. Die Geschäftslogik ist in Service-Klassen ausgelagert, während die Repositories den Datenzugriff übernehmen.
Diese klare Aufteilung verbessert die Lesbarkeit des Codes und erleichtert das Testen einzelner Komponenten.

## Interaktion der Objekte
Die Objekte interagieren über klar definierte Methoden miteinander. Die Logik ist nicht zentral gebuendelt, sondern sinnvoll auf die entsprechenden Klassen verteilt. Dadurch entsteht ein gut strukturiertes Zusammenspiel der Objekte.

# 4. Vererbung und Polymorphie 

## Einsatz objektorientierter Konzepte
In unserem Backend nutzen wir objektorientierte Konzepte wie Kapselung und Abstraktion. Die Struktur des Codes ist so aufgebaut, dass Erweiterungen möglich sind und bestehende Funktionalitäten nicht unnötig angepasst werden müssen.
## Bewertung der Vererbung und Polymorphie
In der aktuellen Version des Backends wird bewusst auf komplexe Vererbungshierarchien verzichtet, da die vorhandenen fachlichen Konzepte dies nicht zwingend erfordern. Stattdessen liegt der Fokus auf einer klaren und verständlichen Struktur mit eindeutig abgegrenzten Klassen.

# 5. Qualitätssicherung durch Code-Konventionen und Reviews (E1)

## Ziel der Qualitätssicherung
Die Qualitätssicherung dient dazu, die korrekte, stabile und sichere Funktion des Backends systematisch zu überprüfen. Ziel ist es sicherzustellen, dass sowohl erfolgreiche Abläufe als auch Fehler- und Sicherheitsfälle korrekt behandelt werden und das Backend konsistent reagiert.
Die Überprüfung erfolgte durch strukturierte Tests der REST-API, um die Funktionalität nachvollziehbar zu validieren.

## Durchführung der Tests
Die Tests wurden manuell über die integrierte Swagger-UI (OpenAPI) durchgeführt. Dabei wurden die einzelnen REST-Endpunkte direkt über die Weboberfläche aufgerufen und mit unterschiedlichen Eingabedaten getestet.
 
<img width="478" height="271" alt="image" src="https://github.com/user-attachments/assets/75d3455d-b164-4a03-91fb-d4a25421d557" />
<img width="668" height="306" alt="image" src="https://github.com/user-attachments/assets/687ab154-215c-4bcf-a29a-30c02d1e51c2" />
<img width="423" height="302" alt="image" src="https://github.com/user-attachments/assets/45dc8503-abd5-4edd-8160-d3bca99642bb" />
<img width="461" height="279" alt="image" src="https://github.com/user-attachments/assets/8ae55df5-e76b-470c-87f1-2ec74279d785" />



