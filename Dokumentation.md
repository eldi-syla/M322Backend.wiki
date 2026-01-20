# 1. Objektorientiertes Design erstellen

## Analyse der Projektidee und Anforderungen

Am Anfang unseres Projekts haben wir entschieden, ein eigenes Backend zu machen. Das Ziel war, eine Anwendung zu bauen, die Benutzer und ihre Inhalte verwaltet.
Wir haben uns überlegt, was das Backend alles können soll und welche Funktionen wichtig sind. Dabei war uns wichtig, dass alles übersichtlich bleibt und später erweitert werden kann. Diese Überlegungen haben uns geholfen, das Projekt gut zu planen.

## Ableitung von Klassenkandidaten

Nach der Analyse haben wir überlegt, welche Klassen wir brauchen. Die wichtigsten Klassen sind User und Comment.
Die User-Klasse speichert Informationen über die Benutzer. Die Comment-Klasse speichert Kommentare, die von Benutzern erstellt werden.
Zusätzlich gibt es weitere Klassen, die im Hintergrund helfen, zum Beispiel für das Speichern von Daten oder für die Verarbeitung von Anfragen. Jede Klasse hat dabei eine eigene Aufgabe.

## Strukturierung und Abstraktion

Damit der Code übersichtlich bleibt, haben wir das Projekt in verschiedene Bereiche aufgeteilt.
Die Logik, der Zugriff auf die Daten und die Schnittstellen sind voneinander getrennt. So ist der Code einfacher zu verstehen und leichter zu verbessern oder zu erweitern.

# 2. Objektorientiert modellieren

## Modellierung des objektorientierten Modells
Das objektorientierte Modell unseres Backends bildet die fachlichen Konzepte klar ab. Die Beziehungen zwischen Benutzern und Kommentaren wurden bewusst modelliert und fachlich sinnvoll umgesetzt. Dabei haben wir darauf geachtet, dass die Datenstrukturen realitätsnah und konsistent sind.

## Berücksichtigung architektonischer Aspekte
Bei der Modellierung haben wir eine klare Schichtenarchitektur umgesetzt. Das Backend ist in Controller-, Service- und Repository-Schicht unterteilt. Diese Struktur ermöglicht eine saubere Trennung der Verantwortlichkeiten und sorgt dafür, dass einzelne Komponenten unabhängig voneinander angepasst werden können.

## Kritische Betrachtung des Modells
Während der Umsetzung haben wir unser Modell laufend überprüft und verbessert. Um die interne Struktur des Backends nicht direkt nach aussen freizugeben, setzen wir konsequent Data-Transfer-Objects ein. Dadurch bleibt die API stabil, auch wenn sich interne Implementierungen ändern.

# 3. Objektorientiert implementieren

## Modellierung des objektorientierten Modells

In unserem Backend haben wir ein Modell erstellt, das gut zeigt, wie Benutzer und Kommentare zusammenhängen.
Ein Benutzer kann zum Beispiel mehrere Kommentare schreiben. Diese Beziehungen haben wir bewusst so geplant, dass sie logisch und realistisch sind.
Wir haben darauf geachtet, dass die Daten übersichtlich bleiben und gut zusammenpassen.

## Berücksichtigung architektonischer Aspekte

Beim Modellieren haben wir das Backend in verschiedene Schichten aufgeteilt.
Es gibt eine Controller-Schicht für Anfragen, eine Service-Schicht für die Logik und eine Repository-Schicht für die Daten.
Diese Aufteilung hilft dabei, den Code besser zu verstehen und einfacher zu ändern, ohne alles neu machen zu müssen.

## Kritische Betrachtung des Modells

Während der Arbeit haben wir unser Modell immer wieder angeschaut und verbessert.
Damit nicht alle internen Daten direkt nach aussen sichtbar sind, benutzen wir DTOs.
So bleibt die Schnittstelle stabil, auch wenn wir im Hintergrund etwas am Code ändern.

# 4. Vererbung und Polymorphie 

## Einsatz objektorientierter Konzepte
In unserem Backend nutzen wir objektorientierte Konzepte wie Abstraktion. Die Struktur des Codes ist so aufgebaut, dass Erweiterungen möglich sind und bestehende Funktionalitäten nicht unnötig angepasst werden müssen.

## Bewertung der Vererbung und Polymorphie
In der aktuellen Version des Backends wird bewusst auf komplexe Vererbungen verzichtet. Stattdessen liegt der Fokus auf einer klaren und verständlichen Struktur mit eindeutig abgegrenzten Klassen.

# 5. Qualitätssicherung durch Code-Konventionen und Reviews (E1)

## Ziel der Qualitätssicherung
Die Qualitätssicherung dient dazu, die korrekte, stabile und sichere Funktion des Backends systematisch zu überprüfen. Ziel ist es sicherzustellen, dass sowohl erfolgreiche Abläufe als auch Fehler und Sicherheitsfälle korrekt behandelt werden und das Backend konsistent reagiert.
Die Überprüfung erfolgte durch strukturierte Tests der REST-API, um die Funktionalität nachvollziehbar zu validieren.

## Durchführung der Tests
Die Tests wurden manuell über die integrierte Swagger-UI (OpenAPI) durchgeführt. Dabei wurden die einzelnen REST-Endpunkte direkt über die Weboberfläche aufgerufen und mit unterschiedlichen Eingabedaten getestet.
 
<img width="478" height="271" alt="image" src="https://github.com/user-attachments/assets/75d3455d-b164-4a03-91fb-d4a25421d557" />
<img width="668" height="306" alt="image" src="https://github.com/user-attachments/assets/687ab154-215c-4bcf-a29a-30c02d1e51c2" />
<img width="423" height="302" alt="image" src="https://github.com/user-attachments/assets/45dc8503-abd5-4edd-8160-d3bca99642bb" />
<img width="461" height="279" alt="image" src="https://github.com/user-attachments/assets/8ae55df5-e76b-470c-87f1-2ec74279d785" />



