# Klassenhierarchie für das Vue.js-Projekt

## Übersicht
Diese Dokumentation beschreibt die Struktur und Funktionsweise des Vue.js-Projekts zur Visualisierung einer Klassenhierarchie, die aus SPARQL-Endpunkten abgerufen wird. Das Ziel ist es, eine hierarchische Baumstruktur zu erstellen, bei der die Anzahl der Instanzen für jedes Blatt (Leaf) dynamisch abgerufen und angezeigt wird.

## Hauptkomponenten

### 1. **SPARQL-Endpunkte**
Die Daten werden aus drei verschiedenen SPARQL-Endpunkten geladen:

- `https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/vocabulary/sparql`
- `https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/sachsen/sparql`
- `https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/brandenburg/sparql`

### 2. **Hauptfunktionen**

#### 2.1 `fetchSparqlDataFromEndpoint`
Diese Funktion lädt SPARQL-Daten von einem bestimmten Endpunkt und verarbeitet sie in ein Format, das von der Baumkomponente (`n-tree`) verwendet werden kann. Dabei werden alle Hauptklassen abgerufen und die Anzahl der Instanzen für jede Klasse gezählt.

#### 2.2 `fetchSparqlData_ausklappenFromEndpoint`
Diese Funktion lädt dynamisch die Unterklassen für eine bestimmte Überklasse (URI). Sie prüft auch, ob eine Klasse ein Blatt (Leaf) ist, also keine weiteren Unterklassen oder Instanzen besitzt.

#### 2.3 `fetchSparqlData_getinstancecount`
Diese Funktion zählt die Instanzen einer bestimmten Klasse oder ihrer Unterklassen und gibt die Anzahl zurück. Diese Funktion wird aufgerufen, wenn ein Blattknoten in der Baumstruktur ausgeklappt wird, um die Anzahl der Instanzen anzuzeigen.

#### 2.4 `fetchSparqlData_ausklappen`
Diese Funktion kombiniert die Ergebnisse der SPARQL-Abfragen von allen Endpunkten und gibt die Daten in einem hierarchischen Format zurück.

### 3. **Baumstruktur und dynamisches Laden**

Die Hauptkomponente des Projekts ist eine Baumstruktur (`n-tree`), die dynamisch Unterklassen lädt, sobald ein Knoten ausgeklappt wird. Wenn ein Knoten als Blatt identifiziert wird, wird die Anzahl der Instanzen über die Funktion `fetchSparqlData_getinstancecount` für jeden SPARQL-Endpunkt abgefragt und im Label des Knotens angezeigt.

## Funktionsweise

1. **Initiales Laden der Daten**: Beim Laden der Seite werden die Hauptklassen von allen drei SPARQL-Endpunkten abgefragt. Diese Daten werden in der Baumstruktur angezeigt.

2. **Ausklappen eines Knotens**: Wird ein Knoten ausgeklappt, prüft die Anwendung, ob dieser Knoten Unterklassen hat. Wenn ja, werden diese dynamisch geladen. Wenn der Knoten ein Blatt ist, wird die Anzahl der Instanzen abgefragt.

3. **Anzeigen der Instanzen**: Für Blätter wird die Anzahl der Instanzen aus allen drei SPARQL-Endpunkten zusammengezählt und im Label des Knotens angezeigt.

## Codebeispiele

### Beispiel einer SPARQL-Abfrage zur Zählung von Instanzen
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT (COUNT(?instance) AS ?instanceCount)
WHERE {
  ?instance rdf:type/rdfs:subClassOf* <URI_der_Klasse> .
}
```

**Fabian Müller, Luca Kupfer, Matthias Lauer 22INB-2**